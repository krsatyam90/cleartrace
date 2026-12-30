# ClearTrace

A customer sees a bank debit, but the biller hasn’t confirmed payment. ClearTrace separates those events on a customer receipt and routes conflicting evidence to an operations queue.

[Case study](case-study.pdf) · [Model and measurement notes](measurement.md)

![Payment receipt, event history and review queue](preview.png)

## Try the workflow

Open `index.html` in a browser. The 36 cases are synthetic. The app runs offline and clears changes on reload.

1. Open **CT-1042**. The customer reports a ₹12,480 debit on the due date. Replay the last event and check that the payment history contains no duplicate.
2. Select **Issuer posts**, then **Bank reverses**. Both records stay visible and the case enters review.
3. Assign the case to operations and export the JSON record. Assignment leaves the payment history intact.
4. Reset and inject an amount mismatch. A later posting should leave the exception open.

This prototype cannot initiate payments or contact a bank. Use sample data only.

## Reproduce the checks

Run from the repository root with Node.js and Python 3.

```sh
node test.cjs
python verify.py
```

The JavaScript tests check event handling and model output. The [SQLite exercise](metrics.sql) uses six example bills. Two missing outcomes in the variant group prevent a reliable comparison.
