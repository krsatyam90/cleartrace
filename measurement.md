# ClearTrace measurement notes

The seeded JavaScript generator creates 2,400 training and 600 evaluation snapshots. Logistic regression uses 450 full-batch gradient updates at step size 0.7. Input vector is [1, waiting minutes / 90, due today, checks / 3, bank debit]. Outcome probability is sigmoid of its dot product with [-4,0.55,1.45,1.12,0.48]. This creates a deliberately favorable test. At k=50, 34 versus 19 of 145 simulated positives are detected. A score is an ordering device only. Do not use for automated repayment, withholding access, fee decisions or customer claims.

## From prototype to pilot
Obtain permission for historical data. Match a tokenized bill, attempt, provider reference, amount in minor units and currency. Keep one event per provider and event ID using durable uniqueness checks. If the same ID carries changed content, quarantine it. Preserve event and receipt timestamps. Compare status with a provider inquiry and settlement files, assign unresolved conflicts to an owner, and require documented human approval for corrections. Define issuer-specific escalation thresholds with operations and compliance. Restrict exports, minimize retention and audit access.

Before a pilot, interview customers who waited, retried and deliberately split bills. Ask them to reconstruct the last payment without suggesting why they retried. Test status comprehension on low-bandwidth devices. Randomize the receipt by customer, retaining ordinary help and identical queue policy. Track confirmed unintended duplicate bills per 1,000 eligible bills, missing outcomes, on-time payment and support minutes. Review receipt changes separately from queue ranking. Stop expansion on credible harm. Validate predictions on later time periods and compare against rules within issuer and language cohorts.

## Evidence
- Google Pay Flex help, product-specific posting delay https://support.google.com/pay/india/answer/16589869?hl=en-IN
- RBI BBPS Directions 2024, reference and disputes https://www.rbi.org.in/scripts/FS_Notification.aspx?Id=12616
- Razorpay webhook handling, an implementation example https://razorpay.com/blog/payment-gateway-webhooks-india/
The demo references are fictional. A BBPS reference is specific to that system. The three sources describe different contexts and do not imply a shared implementation.
