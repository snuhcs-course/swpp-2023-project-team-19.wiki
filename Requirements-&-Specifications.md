## Document Revision History
Rev. 1.0 2023-10-08 - initial version


## Project Abstract


## Customer


## Competitive Landscape 



## User Stories
### Sign-up page
* Feature: **Sign up**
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
  1. When the user fills in user information and clicks on the "Sign up" button, the user should see the "Home" page.

### Log-in page
* Feature: **Log in**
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
  1. When the user fills in user information and clicks on the "Log in" button, the user is logged in and sees the "Home" page.

### Home page
* Feature: **Explore available events**
* Actor: User who wants to explore new available events randomly
* Precondition: The user is logged in.
* Trigger: After the user is logged in or navigates to the "Home" page
* Scenario:
  1. The page displays list of available events.
  2. The user scrolls down to explore more available events.
  3. The user selects an event and enters 'Event Info' page.
* Exception:
  1. No available event at the moment.
* Acceptance test:
  1. When the user navigates to the "Home" page, a list of new available events should be shown on the page.  
  2. When the user clicks on an event, the user should be able to navigate to "Event Info" page.

### Event Info Page [PARTICIPANT]
* Feature: **View the details of an event and apply for joining**
* Actor: User who wants to view the detailed info of a certain event and join the event
* Precondition: The user is logged in.
* Trigger: The user clicks on an event in the "Home" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions.
  2. The user scrolls to the bottom of the page, clicks on the "Apply" button to join the event.
  3. The user fills in name and contact details as prompted, clicks on the "Apply" button to send the application.
* Exception:
  1. The user does not fill in all the fields as required.
  2. The user is the organizer of the event.
* Acceptance test:
  1. When the user clicks on the "Apply" button, the user will be required to fill in name and contact details.
  2. After filling in all the details and clicking on "Apply" button, "Application sent" message is shown and user is redirected to "Events" page.


* Feature: **Cancel a joined event**
* Actor: User who wants to redraw from an upcoming event
* Precondition: The user is logged in and has joined an upcoming event.
* Trigger: The user clicks on an event in the "Events" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions.
  2. The user scrolls to the bottom of the page, clicks on the "Cancel" button to redraw from the event.
  3. The user is asked to confirm the cancellation and clicks on the “Yes” button to confirm cancellation.
  4. "Cancelled success" message is shown, and user is redirected to "Events" page.
* Exception:
  1. The user is the organizer of the event.
* Acceptance test:
  1. When the user clicks on the "Cancel" button, the user will be asked again for cancellation confirmation.
  2. When the user clicks on "Yes" button, "Cancelled success" message is shown, and user is redirected to "Events" page.
  3. Else, when the user clicks on “No” button, the user will stay in the “Event Info” page.

### Event Info Page [ORGANIZER]
* Feature: **Delete an event**
* Actor: User who wants to delete an upcoming event
* Precondition: The user is logged in and is the organizer of the event.
* Trigger: The user clicks on an event in the "Profile" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions.
  2. The user scrolls to the bottom of the page, clicks on the "Delete" button to delete the event.
  3. The user is asked to confirm the deletion and clicks on the “Yes” button to confirm.
  4. "Event deleted" message is shown, and user is redirected to "Profile" page.
* Exception:
  1.  None
* Acceptance test:
  1. When the user clicks on the "Delete" button, the user will be asked again for confirmation.
  2. When the user clicks on "Yes" button, "Event deleted" message is shown, and user is redirected to "Profile" page.
  3. Else, when the user clicks on “No” button, the user will stay in the “Event Info” page.


* Feature: **View the details of an event**
* Actor: User who wants to view the detailed info of a certain event created by oneself.
* Precondition: The user is logged in and is the organizer of the event.
* Trigger: The user clicks on an event in the "Profile" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions, and also the information of participants (name and phone number).
* Exception:
  1. There is no participant in the event.
* Acceptance test:
  1. When the user is in the “Event info” page as an organizer, the user can see the list of participants and their info respectively.


### Events Page
* Feature: **View the joined upcoming events **
* Actor: User who wants to view the list of upcoming events that the user has applied for
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Events" page or is redirected after applying for an event.
* Scenario:
  1. The page displays the list of upcoming events that the user has applied.
* Exception:
  1. The user does not have any upcoming event.
* Acceptance test:
  1. When the user clicks on an upcoming event in the “Events” page, the user should be able to navigate to "Event Info" page.


### Event Creation Page
* Feature: **Create new event **
* Actor: User who wants to organize a new event
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Event Creation" page by clicking on “+” button.
* Scenario:
  1. The page displays a form for creating a new event.
  2. The user fills in required details such as title of event, date, location, number of people, etc.
* Exception:
  1. The user does not fill in all required fields.
* Acceptance test:
  1. Given the user has filled in all the mandatory fields, when the user clicks on “Create” button, the user should be redirected to “Profile” page which shows the event created by the user.
  2. The event created should be added to the available events list which is shown in the “Main” page.


### Profile Page
* Feature: **View events created**
* Actor: User(organizer) who wants to view the event(s) created
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Profile" page.
* Scenario:
  1. The page displays a list of events created by the user.
  2. The user clicks on the event and navigate to the “Event Info” page.
* Exception:
  1. The user does not create any event yet.
* Acceptance test:
  1. Given the user has filled in all the mandatory fields, when the user clicks on “Create” button, the user should be redirected to “Profile” page which shows the event created by the user.
  2. The event created should be added to the available events list which is shown in the “Main” page.


### Search Page
* Feature: **Search events**
* Actor: User who wants to explore available events based on own interests
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Search" page.
* Scenario:
  1. The user enters keywords to find matching available events.
  2. The events which matched the keywords are shown.
* Exception:
  1. There is no event available at the moment.
* Acceptance test:
  1. When the user enters keywords of interest, the system will filter and show matching events on the display.
  2. When the user clicks on an event among the search result, the user is redirected to “Event Info” page.


## User Interface Requirements




