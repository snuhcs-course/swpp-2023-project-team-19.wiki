## Document Revision History
Rev. 1.0 2023-10-08 - initial version


## Project Abstract


## Customer


## Competitive Landscape 




## User Stories
### Page: Sign-up
* Feature: Sign up
* Actors: User
* Preconditions: The user is not registered
* Trigger: The user clicks on the "Sign up" button
* Scenario:
  1. The user fills in name, email, password, and password confirm
  2. The user clicks the "Sign up" button
* Exception:
  1. The email has already existed
  2. Password and password confirm fields do not match
  3. The user does not fill in all fields
* Acceptance test:
  1. When the user fills in user information and clicks on the "Sign up" button, the user should see the "Event Explorer" page.

### Page: Log-in
* Feature: Log in
* Actors: User
* Preconditions: The user is registered
* Trigger: The user clicks on the "Log in" button
* Scenario:
  1. The user fills in email and password
  2. The user clicks the "Log in" button
* Exception:
  1. The email does not exist
  2. Password input does not match with the registered email's password
* Acceptance test:
  1. When the user fills in user information and clicks on the "Log in" button, the user is logged in and sees the "Event Explorer" page.

### Page: Event Explorer
* Feature: To explore available events
* Actors: Users who are logged in
* Preconditions: The user is logged in
* Trigger: After the user is logged in or navigates to the 'Event Explorer' page
* Scenario:
  1. The user fills in name, email, password, and password confirm
  2. The user clicks the "Sign up" button
* Exception:
  1. The email has already existed
  2. Password and password confirm fields do not match
  3. The user does not fill in all fields
* Acceptance test:
  1. When the user fills in user information and clicks on the "Sign up" button, the user should see the "Event Explorer" page.

### Page: Search

### Page: Event creation

### Page: Event View

### Page: My Page



## User Interface Requirements




