# Bank account matching

## Part 1 · Exact names

A merchant has saved several bank accounts. A payout request includes the merchant ID and the recipient’s name but no account ID. Determine whether the request identifies exactly one saved account. Never choose arbitrarily between accounts with the same name.

Read [accounts.json](part1/accounts.json) and [requests.csv](part1/requests.csv). Both files use UTF-8. Account IDs and request IDs are unique strings. All fields are present and nonempty. You may assume valid input.

Build a program that reads both files and writes a JSON array in request order. Each result must include the original `request_id`, a `status` string and an `account_ids` array.

- Consider only accounts belonging to the request’s merchant.
- Compare the request’s `name` with `holder_name` exactly. Case, punctuation and every space count.
- Return `MATCH` for one candidate, `NO_MATCH` for zero and `AMBIGUOUS` for more than one.
- Include every matching account ID in the order it appears in the accounts file. Use an empty list when there are no matches.
- Each request is independent. An account can match multiple requests.

## Part 2 · Normalized names and aliases

A bank may record “Sam O’Neil” while a merchant enters “Sam O'Neil”. Some businesses also trade under another name. Use [accounts.json](part2/accounts.json) and [requests.csv](part2/requests.csv). Each account now has an `aliases` list, which may be empty.

Compare the submitted name with both the holder name and every alias for the same merchant. Normalize all names in this order.

1. Apply Unicode case folding. Keep accents.
2. Replace each character that is neither a letter nor a digit with a space.
3. Collapse runs of spaces to one space and trim both ends.

An empty normalized name never matches. All matching names have equal priority, even if one matches the raw input exactly. Count each account only once, even when several aliases match. Keep the Part 1 output format, file order and merchant boundaries.

## Part 3 · Typo tolerance and confidence scores

A customer enters “Jon Ston” instead of “Jon Stone”. Use [accounts.json](part3/accounts.json) and [requests.csv](part3/requests.csv) to find the closest eligible account while rejecting weak matches.

Apply Part 2 normalization and merchant filtering. Score each nonempty normalized holder name and alias against the normalized request. Use Levenshtein distance, where inserting, deleting or substituting one character costs one. Adjacent swaps have no special discount. Spaces count as characters.

```text
similarity = 1 - distance / max(len(request_name), len(candidate_name))
```

- An account’s score is its highest similarity across its names. Only the highest scoring accounts for the merchant can be returned. Keep all ties in file order.
- Accept a best score of **0.80 or higher**. One winner gives `MATCH` and multiple winners give `AMBIGUOUS`. A perfect match therefore wins over every near match.
- Return `NO_MATCH` with `account_ids: []` and `score: null` for an empty normalized request, no eligible names or a best score below 0.80.
- Add a numeric `score` to successful and ambiguous results. Compare scores before rounding. Round to four decimal places only for output, using ties to even. Parts 1 and 2 keep their original three fields.

## Deliverables

Write your own implementation and automated tests for all three parts. Include instructions for running each part and your tests. Keep earlier parts working as you add new requirements.

Be ready to discuss how your approach scales to 100,000 accounts and 100,000 requests and how you would avoid unnecessary distance calculations.
