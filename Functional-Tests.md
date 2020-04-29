# Functional Tests
## Payments
Payments comprise many moving parts (Stripe API, database integration, front-end validation), so the functional test approach was taken to carry out testing.

Valid test cards taken from [Stripe Docs](https://stripe.com/docs/testing)

### 29/04/20

Normal data:

| No  | Item       | Type             | Card Number      | Expiry | CVC | Expected Result | Result | Action Taken |
| --- | ---        | ---              | ---              | ---    | --- | ---             | ---    |---          |
| 0   | Activity 1 | Visa        | 4242424242424242 | 01/22  | 000 | Confirmed      | Confirmed | None   |
| 1   | Activity 2 | Visa Debit       | 4000056655665556 | 04/22  | 000 | Confirmed | Confirmed | None         |
| 2   | Activity 3 | Mastercard       | 5555555555554444 | 01/22  | 000 | Confirmed | Confirmed | None         |
| 3   | Activity 4 | Mastercard Debit | 5200828282828210 | 04/22  | 000 | Confirmed | Confirmed | None         |
| 4   | Activity 5 | American Express | 378282246310005  | 01/22  | 000 | Confirmed | Confirmed | None         |
| 5   | Activity 6 | Diners Club      | 3056930009020004 | 01/22  | 000 | Confirmed | Card declined | Stripe API issue, None taken         |

Extreme data:

| No  | Item       | Type             | Card Number      | Expiry | CVC | Expected Result | Result | Action Taken |
| --- | --- | ---              | ---              | ---    | --- | ---             | ---    |---          |
| 6   | Squash Monthly | Visa             | 4242424242424242 | 04/20  | 000 | OK              | | None         |
| 7   | Squash Annual | Visa Debit       | 4000056655665556 | 04/20  | 000 | OK              | | None         |
| 8   | Running Monthly | Mastercard       | 5555555555554444 | 04/20  | 000 | OK              | | None         |
| 9   | Running Annual | Mastercard Debit | 5200828282828210 | 04/20  | 000 | OK              | | None         |
| 10  | Sports Pass | American Express | 378282246310005  | 04/20  | 000 | OK              | | None         |
| 11  | Sports Pass | Diners Club      | 3056930009020004 | 04/20  | 000 | OK              | | None         |

Abnormal data:

| No   | Item |  Type             | Card Number      | Expiry | CVC | Expected Result | Result | Action Taken |
| ---  | ---  | ---              | ---              | ---    | --- | ---             | ---    |---          |
| 12   | Activity 1 | Visa             | 4242424242424242 | 01/01  | 000 | ERROR           | | None         |
| 13   | Activity 2 | Visa             | 4242424242424242 | 99/22  | 000 | ERROR              | | None         |
| 14   | Activity 3 | Visa             | 4242424242424242 | 1  | 000 | ERROR             | | None         |
| 15   | Activity 4 | Visa             | 4242424242424242 |   | 000 | ERROR          | | None         |
| 16   | Activity 5 | Mastercard       | 5555555555554444 | 01/22  | 9 | ERROR              | | None         |
| 17   | Squash Monthly | Mastercard      | 5555555555554444 | 01/22  | 9999 | ERROR              | | None         |
| 18   | Squash Annual | Mastercard       | 5555555555554444 | 01/22  |  | ERROR         | | None         |
| 19   | Running Monthly | Invalid          | 1 | 01/22  | 000 | ERROR              | | None         |
| 20   | Running Annual | Invalid          | abcdabcdabcdabcd | 01/22  | 000 | ERROR              | | None         |
| 21   | Sports Pass | Invalid          | 42424242424242424242424242424242 | 01/22  | 000 | ERROR      | | None |
| 22   | Sports Pass | Invalid          |  | 01/22  | 000 | ERROR              | | None         |