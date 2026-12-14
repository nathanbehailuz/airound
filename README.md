# Refund Allocation Engine

A shopper pays $100 using a $50 credit card charge, $30 from a wallet and a $20 gift card. They return one item and ask for $60 back. Which accounts should receive the money? What happens when they return a second item?

Build a program that reads orders, refund requests and payment policies from disk and writes a JSON report. Use any language. Each part adds a requirement to the previous one. Keep earlier datasets working.

| Start here | What changes |
| --- | --- |
| [Part 1 · Priority](#part-1---priority-based-refunds) | Split a refund across the original payment methods. |
| [Part 2 · Repeat requests](#part-2---partial-refunds-and-retries) | Process partial refunds and retries without paying twice. |
| [Part 3 · Merchant policies](#part-3---merchant-policies-and-unavailable-providers) | Support proportional refunds and unavailable providers. |

## File conventions

Each folder contains a complete, independent dataset. Start every run with the original balances. Process CSV rows in file order. Files are well formed, IDs are case-sensitive strings and all amounts are integer US cents. Dollar values in the examples are for readability.

- `orders.json` contains an array of orders. Each unique `order_id` has a `payments` object mapping each original payment method to its positive contribution. Their sum is the order total.
- `refund_requests.csv` has one row per submission. The fields are `request_id`, `order_id` and `amount_cents`.
- Parts 1 and 2 use `config.json`. Part 3 replaces that file with merchant policies and provider availability.

## Deliverables

Provide a command that runs your program against any one folder, the resulting JSON report and automated tests. The program should work when the input values change. For every approval, verify that the allocations add up to the requested amount and no method receives more than its remaining balance. For every rejection or duplicate, verify that balances stay unchanged.

## Part 1 - Priority-based refunds

Read [orders.json](part1/orders.json), [refund_requests.csv](part1/refund_requests.csv) and [config.json](part1/config.json). Each order receives at most one request and all request IDs are unique.

The merchant wants gift cards refunded first, then wallets, then credit cards. Read this order from the configuration.

```json
{
  "refund_priority": ["GIFT_CARD", "WALLET", "CREDIT_CARD"]
}
```

Use as much of the first method's contribution as needed before moving to the next. Skip methods absent from the order. The priority list covers all supported methods.

### Example

Order O1 receives a $60 request.

| Payment method | Original payment | Refund |
| --- | ---: | ---: |
| Gift card | $20 | $20 |
| Wallet | $30 | $30 |
| Credit card | $50 | $10 |

### Report

Return a single JSON object with a results array. Include one entry per CSV row in input order. Include only positive allocations. For a rejection, return an empty allocation object and a reason. Check these conditions in order.

| Condition | Reason |
| --- | --- |
| Unknown order ID | `ORDER_NOT_FOUND` |
| Zero or negative amount | `INVALID_AMOUNT` |
| Amount exceeds the order balance | `INSUFFICIENT_BALANCE` |

The first two rows produce this excerpt.

```json
{
  "results": [
    {
      "request_id": "R1",
      "order_id": "O1",
      "status": "APPROVED",
      "allocations_cents": {"GIFT_CARD": 2000, "WALLET": 3000, "CREDIT_CARD": 1000}
    },
    {
      "request_id": "R2",
      "order_id": "O2",
      "status": "REJECTED",
      "reason": "INSUFFICIENT_BALANCE",
      "allocations_cents": {}
    }
  ]
}
```

Check your report against the full file. It should contain two approvals and three rejections.

## Part 2 - Partial refunds and retries

Use the [Part 1 rules](#part-1---priority-based-refunds) with the Part 2 [orders](part2/orders.json), [requests](part2/refund_requests.csv) and [priority configuration](part2/config.json).

A shopper may return items separately. A network retry can also deliver a request you have already processed.

- Process rows in file order. A request ID is unique across all orders in the file. Every repeated ID has the same payload.
- Check for a repeated ID before validating the row. Even a rejected first submission counts as seen. For each repeat, return `DUPLICATE` with empty allocations and omit the reason.
- Validate against the order's remaining balance. Continue to use `INSUFFICIENT_BALANCE` if the request exceeds it.
- Only approved requests reduce balances. Keep each order's balances independent. A rejected request pays nothing, even if part of it would fit.

### Example

O1 starts with $20 on a gift card, $30 in a wallet and $50 on a credit card.

| Request | Amount | Gift card | Wallet | Credit card | Status |
| --- | ---: | ---: | ---: | ---: | --- |
| R1 | $35 | $20 | $15 | $0 | Approved |
| R2 | $40 | $0 | $15 | $25 | Approved |
| R2 | $40 | — | — | — | Duplicate |
| R3 | $30 | — | — | — | Rejected |
| R4 | $25 | $0 | $0 | $25 | Approved |

R3 exceeds the remaining $25. R4 can still refund that entire amount.

### Report

Keep the results array and add a top-level `remaining_cents` object keyed by order ID. Include every order and every original method, even if its balance is zero or the order received no requests.

For O1, the entry inside `remaining_cents` is:

```json
{"O1": {"GIFT_CARD": 0, "WALLET": 0, "CREDIT_CARD": 0}}
```

Across the complete file, expect four approvals, two rejections and two duplicates. O2 should retain $10 and O3 should retain $7.

## Part 3 - Merchant policies and unavailable providers

Keep the [Part 2 report and retry rules](#part-2---partial-refunds-and-retries). Each [order](part3/orders.json) now includes a merchant_id. Read [requests](part3/refund_requests.csv), [merchant policies](part3/merchant_policies.json) and [provider availability](part3/provider_availability.json). All merchants and methods have configuration entries.

### Choose the merchant's strategy

```json
{
  "MERCHANT_001": {
    "strategy": "PRIORITY",
    "priority": ["GIFT_CARD", "WALLET", "CREDIT_CARD"]
  },
  "MERCHANT_002": {
    "strategy": "PROPORTIONAL"
  }
}
```

**PRIORITY** follows the merchant's list, skipping unavailable methods.

**PROPORTIONAL** splits the request according to each available method's share of the remaining eligible balance. Recalculate shares for each request. Exclude exhausted methods.

#### Example with all providers available

| Payment method | Remaining balance | Share | $40 refund |
| --- | ---: | ---: | ---: |
| Credit card | $50 | 50% | $20 |
| Wallet | $30 | 30% | $12 |
| Gift card | $20 | 20% | $8 |

#### Example with a wallet outage

The supplied file uses these settings throughout the run.

```json
{"GIFT_CARD": true, "WALLET": false, "CREDIT_CARD": true}
```

For the same $40 request on a fresh order, only $70 is eligible. Under PROPORTIONAL, return $28.57 to the card and $11.43 to the gift card. Under PRIORITY, return $20 to the gift card and $20 to the card. In both cases the wallet keeps its $30 balance.

### Rounding and rejection rules

- For each proportional share, round down to whole cents. Give the leftover cents one at a time to methods with the largest fractional remainders first. Break ties by ascending method name. For equal shares of one cent, CREDIT_CARD wins over GIFT_CARD.
- Apply previous validation rules first. If the total balance covers the request but available methods cannot, reject the whole request with `INSUFFICIENT_AVAILABLE_BALANCE`. Unavailable balances remain in the final report.
- Keep the Part 2 JSON format. A method's availability applies to all merchants.

### Check your run

The supplied file should yield five approvals, two rejections and one duplicate. O2 should finish with only its $30 wallet balance. As a separate test, enable the wallet and rerun from fresh balances. R1 should reproduce the all-providers example above.
