## Document Revision History
Rev. 1.0 2023-10-08 - initial version


## Project Abstract


## Customer


## Competitive Landscape 




## User Stories
### Sign-up page
* Feature: Sign up
* Actor: New user
* Precondition: The user is not registered.
* Trigger: The user clicks on the "Sign up" button.
* Scenario:
  1. The user fills in name, email, password, and password confirm.
  2. The user clicks the "Sign up" button.
* Exception:
  1. The email has already existed.
  2. Password and password confirm fields do not match.
  3. The user does not fill in all fields.
* Acceptance test:
  1. When the user fills in user information and clicks on the "Sign up" button, the user should see the "Event Explorer" page.

### Log-in page
* Feature: Log in
* Actor: Registered user
* Precondition: The user is registered.
* Trigger: The user clicks on the "Log in" button.
* Scenario:
  1. The user fills in email and password.
  2. The user clicks the "Log in" button.
* Exception:
  1. The email does not exist.
  2. Password input does not match with the registered email's password.
* Acceptance test:
  1. When the user fills in user information and clicks on the "Log in" button, the user is logged in and sees the "Event Explorer" page.

### Event Explorer page
* Feature: To explore available events
* Actor: User who wants to explore new available events randomly
* Precondition: The user is logged in.
* Trigger: After the user is logged in or navigates to the 'Event Explorer' page
* Scenario:
  1. The page displays list of available events.
  2. The user scrolls down to explore more available events.
  3. The user selects an event and enters 'Event Info' page.
* Exception:
  1. No available event at the moment.
* Acceptance test:
  1. When the user navigates to the 'Event Explorer' page, a list of new available events should be shown on the page.  
  2. When the user clicks on an event, the user should be able to navigate to 'Event Info' page.

### Event Info Page
* Feature: To view the details of an event
* Actor: User who wants to view the detailed info of a certain event
* Precondition: The user is logged in.
* Trigger: The user clicks on an event in the 'Event Explorer' page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions.
  2. The user scrolls to the bottom of the page, click on the 'Apply' button to join the event.
  3. The user fills in name and contact details as prompted, clicks on the 'Confirm' button to send the application.
* Exception:
  1. The user does not fill in all the fields as required.
* Acceptance test:
  1. When the user clicks on the 'Apply' button, the user will be required to fill in name and contact details.
  2. After filling in all the details and clicking on 'Confirm' button, 'Application sent' alert is shown and user is redirected to 'Event View' page.

### Event View Page


### Page: Search

### Page: Event creation



### Page: My Page



## User Interface Requirements




