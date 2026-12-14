# Where did the money go?

Your payments platform records a successful charge as soon as a customer pays. Later, the bank sends a file listing the money it deposited into your account. Finance needs to know which charges have been paid in full, which need investigation, and whether the bank reported deposits you don't recognize.

Build a program that reads the supplied files from disk and produces a JSON report.

## Part 1: Reconcile one deposit per charge

Start with the files in part1/. Each run covers one complete reporting period. All amounts are integer US cents. The files are well formed and rows may appear in any order.

- `transactions.json` is an array of successful charges. Each has a unique reference and a positive amount_cents.
- `settlements.csv` contains `settlement_id`,` reference` and `net_cents`. Each row represents a bank deposit. In this part the bank charges no fees.
- Match references exactly, including case. A `settlement_id` identifies a single deposit across the entire file. The bank sometimes repeats a row. Repeated IDs always have identical data. Count the deposit once and report its ID once, even if it appears three times.
- A deposit with no corresponding charge is an orphan. Report its settlement ID separately.

Produce one result for every internal charge. Use MATCHED if the deposit equals the charge, MISSING if no deposit exists, and AMOUNT_MISMATCH if a deposit exists for a different amount.

### Report format

For a charge of 2500 cents with a deposit of 2400 cents, and no other records, return:

```json
{
  "results": [
    {
      "reference": "TX-101",
      "expected_cents": 2500,
      "accounted_cents": 2400,
      "difference_cents": -100,
      "status": "AMOUNT_MISMATCH"
    }
  ],
  "duplicate_settlement_ids": [],
  "orphan_settlement_ids": [],
  "counts": {"AMOUNT_MISMATCH": 1}
}
```

difference_cents is accounted_cents minus expected_cents. A missing deposit accounts for zero cents. Sort results by reference and each ID list by ID, all ascending lexicographically. Include only statuses that occur in counts. A repeated orphan belongs in both ID lists.

### Check your run

The supplied Part 1 files should produce 6 results, with 3 MATCHED, 2 AMOUNT_MISMATCH and 1 MISSING. The duplicate list is ["S-002"] and the orphan list is ["S-007"].


---
## Part 2: The bank changes its settlement process

Finance has received a new export. A single charge can now be paid out in several deposits, and the bank deducts a fee from each deposit. Finance also accepts small rounding differences. Extend your program so it still supports Part 1.

Use the three files in part2/. These are a fresh reporting period. Do not carry records across runs.

- The CSV adds fee_cents. A deposit with net_cents of 970 and fee_cents of 30 accounts for 1000 cents of the original charge.
- Several distinct settlement IDs can share a reference. Even two deposits with identical amounts can be legitimate. The duplicate and orphan rules still apply.
- Read tolerance_cents from config.json. It is a nonnegative integer. Apply the tolerance once per charge after accounting for all its deposits. Keep the actual signed difference in the report, even for a match.

Use the same output format with these statuses:

| Status | Condition |
| --- | --- |
| MISSING | No deposit exists, even when the charge is within the tolerance of zero. |
| MATCHED | At least one deposit exists and the absolute difference is at most the tolerance. |
| PARTIAL | The shortfall exceeds the tolerance. |
| OVERPAID | The excess exceeds the tolerance. |

### Example

A customer pays 10000 cents. The bank sends two deposits.

| Settlement ID | Net cents | Fee cents |
| --- | ---: | ---: |
| D-1 | 5800 | 200 |
| D-2 | 3898 | 100 |

With a tolerance of 2 cents, the result is MATCHED with accounted_cents of 9998 and difference_cents of -2. With a tolerance of 1 cent, the same charge is PARTIAL.

### Check your run

With the supplied configuration, expect 8 results, with 4 MATCHED, 2 PARTIAL, 1 OVERPAID and 1 MISSING. Expect two distinct duplicate IDs and one orphan ID. With zero tolerance, only two charges should remain MATCHED.
