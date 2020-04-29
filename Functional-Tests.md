# Functional Tests
## Payments
Payments comprise many moving parts (Stripe API, database integration, front-end validation), so the functional test approach was taken to carry out testing.

Valid test cards taken from [Stripe Docs](https://stripe.com/docs/testing)

### 29/04/20

Normal data:

| No  | Type             | Card Number      | Expiry | CVC | Expected Result | Result | Action Taken |
| --- | ---              | ---              | ---    | --- | ---             | ---    |---          |
| 0   | Visa             | 4242424242424242 | 01/22  | 000 | OK              | | None         |
| 1   | Visa Debit       | 4000056655665556 | 04/22  | 000 | OK              | | None         |
| 2   | Mastercard       | 5555555555554444 | 01/22  | 000 | OK              | | None         |
| 3   | Mastercard Debit | 5200828282828210 | 04/22  | 000 | OK              | | None         |
| 4   | American Express | 378282246310005  | 01/22  | 000 | OK              | | None         |
| 5   | Diners Club      | 3056930009020004 | 01/22  | 000 | OK              | | None         |

Extreme data:

| No  | Type             | Card Number      | Expiry | CVC | Expected Result | Result | Action Taken |
| --- | ---              | ---              | ---    | --- | ---             | ---    |---          |
| 6   | Visa             | 4242424242424242 | 04/20  | 000 | OK              | | None         |
| 7   | Visa Debit       | 4000056655665556 | 04/20  | 000 | OK              | | None         |
| 8   | Mastercard       | 5555555555554444 | 04/20  | 000 | OK              | | None         |
| 9   | Mastercard Debit | 5200828282828210 | 04/20  | 000 | OK              | | None         |
| 10  | American Express | 378282246310005  | 04/20  | 000 | OK              | | None         |
| 11  | Diners Club      | 3056930009020004 | 04/20  | 000 | OK              | | None         |

Abnormal data:

| No   | Type             | Card Number      | Expiry | CVC | Expected Result | Result | Action Taken |
| ---  | ---              | ---              | ---    | --- | ---             | ---    |---          |
| 12   | Visa             | 4242424242424242 | 01/01  | 000 | ERROR           | | None         |
| 13   | Visa             | 4242424242424242 | 99/22  | 000 | ERROR              | | None         |
| 14   | Visa             | 4242424242424242 | 1  | 000 | ERROR             | | None         |
| 15   | Visa             | 4242424242424242 |   | 000 | ERROR          | | None         |
| 16   | Mastercard       | 5555555555554444 | 01/22  | 9 | ERROR              | | None         |
| 17   | Mastercard       | 5555555555554444 | 01/22  | 9999 | ERROR              | | None         |
| 18   | Mastercard       | 5555555555554444 | 01/22  |  | ERROR         | | None         |
| 19   | Invalid          | 1 | 01/22  | 000 | ERROR              | | None         |
| 20   | Invalid          | abcdabcdabcdabcd | 01/22  | 000 | ERROR              | | None         |
| 21   | Invalid          | 42424242424242424242424242424242 | 01/22  | 000 | ERROR              | | None         |
| 22   | Invalid          |  | 01/22  | 000 | ERROR              | | None         |