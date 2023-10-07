## Document Revision History
Rev. 1.0 2023-10-08 - initial version


## Project Abstract


## Customer


## Competitive Landscape 



## User Stories
### Sign-up page
> As a new user of the app, I want to register a new account, so that I can explore all events and also create new events.
* Feature: **Sign up**
* Actor: New user
* Precondition: The user is not registered.
* Trigger: The user clicks on the "Sign up" button.
* Scenario:
  1. The user fills in name, email, password, and password confirm.
  2. The user clicks the "Sign up" button.
  3. The user is redirected to "Search" page.
* Exception:
  1. The email has already existed.
  2. Password and password confirm fields do not match.
  3. The user does not fill in all fields.
* Acceptance test:
  1. Given that a new user wants to create a new account, when the user fills in user information and clicks on the "Sign up" button, then the user will have a new account to login and access the app.

### Log-in page
> As a registered user, I want to login my account, so I can use all the app features.
* Feature: **Log in**
* Actor: Registered user
* Precondition: The user is registered.
* Trigger: The user clicks on the "Log in" button.
* Scenario:
  1. The user fills in email and password.
  2. The user clicks the "Log in" button.
  3. The user is redirected to "Search" page.
* Exception:
  1. The email does not exist.
  2. Password input does not match with the registered email's password.
* Acceptance test:
  1. Given that a registered user wants to login, when the user fills in user information and clicks on the "Log in" button, then the user is logged in and sees the "Search" page.

### Search page
> As user who wants to join event, I want to explore the events available, so that I can choose what event to join.
* Feature: **Explore available events**
* Actor: User who wants to explore new available events randomly
* Precondition: The user is logged in.
* Trigger: After the user is logged in or navigates to the "Search" page
* Scenario:
  1. The page displays list of available events.
  2. The user scrolls down to explore more available events.
  3. The user selects an event and enters 'Event Info' page.
* Exception:
  1. No available event at the moment.
* Acceptance test:
  1. Given that a user wants to see what events are available, when the user navigates to the "Search" page, then a list of new available events should be shown on the page.  
  2. Given that a user wants to see the details of a specific event, when the user clicks on an event, then the user should be able to navigate to "Event Info" page.

> As a user who is interested in joining specified events, I want to search for events using keywords, so that I can find events that I want.
* Feature: **Search events**
* Actor: User who wants to explore available events based on own interests
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Search" page.
* Scenario:
  1. The user selects keywords to find matching available events.
  2. The events which matched the keywords are shown.
* Exception:
  1. There is no event available at the moment.
* Acceptance test:
  1. Given that a user wants to find a specific event, when the user selects keywords of interest, then the system will filter and show matching events on the display.
  2. Given that the user found an event he or she is interested, when the user clicks on an event among the search result, then the user is redirected to “Event Info” page.

### Event Info Page [PARTICIPANT]
> As a user who will like to join an event, I want to see the details of an event and apply to join, then I can become a participant of the event.
* Feature: **View the details of an event and apply for joining**
* Actor: User who wants to view the detailed info of a certain event and join the event
* Precondition: The user is logged in.
* Trigger: The user clicks on an event in the "Search" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions.
  2. The user scrolls to the bottom of the page, clicks on the "Apply" button to join the event.
  3. The user fills in name and contact details as prompted, clicks on the "Apply" button to send the application.
* Exception:
  1. The user does not fill in all the fields as required.
  2. The user is the organizer of the event.
* Acceptance test:
  1. Given that the user wants to apply for an event, when the user clicks on the "Apply" button, then the user will be required to fill in name and contact details.
  2. Given that the user needs to fill in information, when the user fills in all the details and clicks on "Apply" button, then "Application Successful" message is shown and user is redirected to "Events" page.

> As a user who want to withdraw from an event, I want to cancel the joined event, so I can remove my application from the event.
* Feature: **Cancel a joined event**
* Actor: User who wants to withdraw from an upcoming event
* Precondition: The user is logged in and has joined an upcoming event.
* Trigger: The user clicks on an event in the "Events" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions.
  2. The user scrolls to the bottom of the page, clicks on the "Cancel event" button to redraw from the event.
  3. The user is asked to confirm the cancellation and clicks on the “Yes” button to confirm cancellation.
  4. "Canceled success" message is shown, and user is redirected to "Events" page.
* Exception:
  1. The user is the organizer of the event.
* Acceptance test:
  1. Given that the user wants to withdraw from the event, when the user clicks on the "Cancel event" button, then the user will be asked again for cancellation confirmation.
  2. When the user clicks on "Yes" button, then "Cancelled success" message is shown, and user is redirected to "Events" page.
  3. Else, when the user clicks on “No” button, then the user will stay in the “Event Info” page.

### Event Info Page [ORGANIZER]
> As a user who cannot host the event created, I want to delete the hosted event, so that I can remove the event from the list of “My events”.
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
  1. Given that a user wants to cancel the event hosted, when the user clicks on the "Delete" button, then the user will be asked again for confirmation.
  2. When the user clicks on "Yes" button, then "Event deleted" message is shown, and user is redirected to "Profile" page.
  3. Else, when the user clicks on “No” button, then the user will stay in the “Event Info” page.

> As a user who has created an event, I want to see the details of the event, so that I can accept/decline applications.
* Feature: **View the details of an event, decide accept/ decline**
* Actor: User(organizer) who wants to view the detailed info of an event and decide to accept or decline applications.
* Precondition: The user is logged in and is the organizer of the event.
* Trigger: The user clicks on an event in the "Profile" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions, and also the information of participants (contacts).
  2. The user clicks on "Accept" or "Decline" button.
* Exception:
  1. There is no participant in the event.
* Acceptance test:
  1. Given that the user wants to check the participants list, when the user is in the “Event info” page as an organizer, then the user can see the list of participants and their info respectively.
  2. Given that the user wants to accept or decline applications, when the user clicks on either "Accept" or "Decline" buttons, then the number of participants should be increased/decreased, the participants will have their event status updated.



### Events Page
> As a user who joined an event, I want to see my upcoming events, so that I can check what events I had joined.
* Feature: **View the joined upcoming events**
* Actor: User who wants to view the list of upcoming events that the user has applied for
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Events" page or is redirected after applying for an event.
* Scenario:
  1. The user clicks on "Pending Events" tab.
  2. The page displays the list of upcoming events that the user has applied. 
  3. The user clicks on "Confirmed Events" tab.
  4. The page displays the list of upcoming events that the user has been accepted by the organizer.
* Exception:
  1. The user does not have any upcoming event.
* Acceptance test:
  1. Given that a user wants to see his or her joined events, when the user clicks on "Pending Events" or "Confirmed Events" tab, then the user can view the list of events that have been applied or accepted.


### Event Creation Page
> As a user who wants to host an event, I can create an event, so that I can find participants who are interested to join my event.
* Feature: **Create new event**
* Actor: User who wants to organize a new event
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Event Creation" page by clicking on “+” button.
* Scenario:
  1. The page displays a form for creating a new event.
  2. The user fills in required details such as title of event, date, location, number of people, etc.
* Exception:
  1. The user does not fill in all required fields.
* Acceptance test:
  1. Given the user has filled in all the mandatory fields, when the user clicks on “Create” button, then the user should be redirected to “Profile” page which shows the event created by the user.
  2. The event created should be added to the available events list which is shown in the “Search” page.


### Profile Page
> As a user who has created event(s), I want to check the events that I have created, so that I have an overview of my events.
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
  1. Given the user wants to see events created by oneself, when the user opens the "Profile" page, then user can see an overview of all events that are created by user.



## User Interface Requirements




