# Unit Tests
## Database
As at 5 April 2020:

| No | Test | Result | Action Taken |
| ---                            | --- | --- | --- |
| 0 | INSERT Sport               | OK   | - |
| 1 | INSERT Activity            | FAIL   | issue #26 opened |
| 3 | INSERT User                | FAIL   | changed birth to DATETIME, set email UNIQUE |
| 4 | INSERT Card                | FAIL   | issue #26 opened |
| 5 | INSERT Card_User           | OK   | - |
| 6 | INSERT Card BookedActivity | OK   | - |
| 7 | INSERT Payment             | OK   | - |