# Unit Tests
## Database
### 05/04/20

| No | Test | Result | Action Taken |
| ---                            | --- | --- | --- |
| 0 | INSERT Sport               | OK   | - |
| 1 | INSERT Activity            | FAIL   | issue #26 opened |
| 3 | INSERT User                | FAIL   | changed birth to DATETIME, set email UNIQUE |
| 4 | INSERT Card                | FAIL   | issue #26 opened |
| 5 | INSERT Card_User           | OK   | - |
| 6 | INSERT Card BookedActivity | OK   | - |
| 7 | INSERT Payment             | OK   | - |


# Non-Functional Requirements
## Security
*  Payment information is stored with service provider; designed for secure storage
*  CSRF protection on all requests
*  Passwords are hashed using MD5 to prevent theft



# User Interface Tests

## Design Patterns
With reference to lectures 5 and 9 of Tom Kelly's UI lectures, the website was observed
for UI patterns to justify a good User Experience (UX).

### 07/04/20 All pages
*  Home Link
*  Sign-in
*  Navigation tabs
*  Fat footer
*  Responsive design

### 07/04/20 Home page
* Carousel

### 07/04/20 Memberships page
* Middle option bias


## Visual Design
With reference to lecture 7 of Tom Kelly's UI lectures, the website was observed
for visual design to justify a good UX.

### 07/04/20 All pages
* blue, green and yellow colour scheme: promotes trust, safety and happiness
* texture: shapes and shading for a clean appearance
* block font: conveys amazement

### 07/04/20 Home, Membership pages
* grouping: Z layout

### 07/04/20 Facilities, Activities, Account pages
* grouping: F layout


## Cognitive Walkthroughs
### 25/03/20 Booking a Kickboxing session next month
Steps taken from Home page:
1.  click on "Book an Activity"
2.  navigate to timetable
3.  click on a date to select a week view
4.  search each date for a kickboxing session
5.  repeat steps 3 and 4 until a kickboxing session is found
6.  click "Book" on the kickboxing entry
7.  click "Proceed to Payment" on the pop-up

Feedback:
*  straightforward navigation between pages
*  good use of colour for grouping items
*  adequate feedback when hovering cursor over buttons
*  searching for kickboxing session using the timetable is cumbersome

Action taken:
*  47e67d8671b5791a47a99ed46a83e588d255ebe8 upcoming activity filter added to make search easier