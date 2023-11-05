## Document Revision History
| Version | Date | Description |
| -------- | ------- | ------- |
| [Rev. 1.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Requirements-&-Specifications/07007d6f9c440103228ef45383898e029f7619d1) | 2023-10-08 | initial version |
| [Rev. 2.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Requirements-&-Specifications/f8544280cace632102fc02f61c378dcc0758fe5d) | 2023-11-05 | Iteration 3: Re-structure the documentation, update new UI & views description, add use cases, add a new non-functional requirements |

## Project Abstract
Foreigners living in South Korea often face difficulties in joining recreational activities due to the language barrier. It is hard for them to find other activities that use foreign language as there is limited information online, especially for self-organized recreation ones. Through the **Gather Now** app, users can create their events, varying from sports events to cultural exchange sessions, and especially specify the language that will be used during the activities. Besides, users can browse the activities hosted by other users and join the activities that they are interested in or feel comfortable with. Koreans who are familiar with or want to learn more about the specific language can also join the related activities. One thing that makes our app stand out is the Naver Map integration. Since other worldwide popular map services such as Google Maps and Apple Maps do not work well in Korea, the integration will help foreign users find the route to the hosting venue more easily.

## Customer
1. Foreigners **living in Korea** who have a hard time searching for self-organized activities conducted in foreign languages 
2. Koreans who would like to participate in activities that use foreign languages

## Competitive Landscape 
|                               |소모임       |Facebook community groups |Gather Now
|-------------------------------|-----------|--------------------------|----------|
| English support               | x         | o                        | o        |
| Local map service integration | x         | Depends on the host      | o        |
| Easy to search for events     | o         | x                        | o        |


## User Cases

Goal: User wishes to join an event using GatherNow app

| Goal | User wishes to join an event using GatherNow app |  |
|----------|----------|----------|
| Precondition    | User is at the login screen   | |
| Success end     | User joins an event           | | 
| Failure end     | User fails to join an event   | |
| Trigger         | User opens the GatherNow app  | |
| Main Success Scenario | 1. User clicks on 'Sign Up' button. | | 
| | 2. 	User enters name, email, password, and password confirm. | |
| | 3. 	User clicks on ‘Sign Up’ button. | |
| | 4. System verifies the user info and logs user in. | |
| | 5. System displays the ‘Home’ page. | |
| | 6. 	User clicks an event shown on the ‘Home’ page. | |
| | 7. 	System displays the ‘Event Info’ page. | |
| | 8. 	User scrolls down and clicks on ‘Apply’ button. | |
| | 9. 	User enters name and contact details as prompted. | |
| | 10.  User clicks on ‘Apply’ button. | | 
| | 11.  System displays ‘Application sent’ message. | | 
| | 12.  System is redirected to ‘Events’ page. | |
| Extensions (error scenarios) | 4a. The email has already existed. |  4a.1 System returns an error message. |
| | | 4a.2 User uses another email to sign up again. |
| | 4b. Password and password confirm fields do not match. | 4b.1 System returns an error message. |
| | | 4b.2 User enters password and password confirm again. |
| | 4c. User does not fill in all fields. | 4c.1 System returns an error message.  |
| | | 4c.2 User fills in all fields as required. |
| | 6a. There is no available event at the moment. | 6a.1 System displays ‘No event available’ message.|
| | | 6a.2 User clicks on ‘+’ button to create new event. |
| | 9a. User does not fill in all fields. | 9a.1 System returns an error message.|
| | | 9a.2 User fills in all fields as required. |
| Variations (alternative scenarios) | 6. User navigates to ‘Search’ page and clicks event found based on the keywords entered. |

Goal: User wishes to create an event using GatherNow app

| Goal | User wishes to create an event using GatherNow app |  |
|----------|----------|----------|
| Primary actor    | Logged-in user   | |
| Precondition    | User is at the Main page           | | 
| Success end     | User creates an event   | |
| Failure end         | User fails to create an event  | |
| Trigger | User clicks on the ‘+’ button |
| Main Success Scenario | 1. 	System displays a form for creating a new event. | | 
| | 2. 	User enters title of events, date, location, details, etc. | |
| | 3. 	User clicks on ‘Create’ button. | |
| | 4. 	System verifies the event info. | |
| | 5. System displays the event on ‘Profile’ page. | |
| Extensions (error scenarios) | 2a. User does not fill in all fields. |  2a.1 System returns an error message. |
| | | 2a.2 User fills in all fields as required. |
| Variations (alternative scenarios) | | |

## User Stories
### Sign-up page
> As a new user of the app, I want to register a new account so that I can explore all events and create new ones.
* Feature: **Sign up**
* Actor: New user
* Precondition: The user is not registered.
* Trigger: The user clicks on the "Sign up" button.
* Scenario:
  1. The user fills in their name, email, password, and password confirmation.
  2. The user clicks the "Sign up" button.
  3. The user is redirected to the "Search" page.
* Exception:
  1. The email has already existed.
  2. Password and password confirm fields do not match.
  3. The user does not fill in all fields.
* Acceptance test:
  1. Given that a new user wants to create a new account, when the user fills in user information and clicks on the "Sign up" button, the user will have a new account to log in and access the app.

### Log-in page
> As a registered user, I want to log in to my account so I can use all the app features.
* Feature: **Log in**
* Actor: Registered user
* Precondition: The user is registered.
* Trigger: The user clicks on the "Log in" button.
* Scenario:
  1. The user fills in their email and password.
  2. The user clicks the "Log in" button.
  3. The user is redirected to the "Search" page.
* Exception:
  1. The email does not exist.
  2. Password input does not match with the registered email's password.
* Acceptance test:
  1. Given that a registered user wants to log in, when the user fills in user information and clicks on the "Log in" button, the user is logged in and sees the "Search" page.

### Search page
> As a user who wants to join an event, I want to explore the events available so that I can choose what event to join.
* Feature: **Explore available events**
* Actor: User who wants to explore new available events randomly
* Precondition: The user is logged in.
* Trigger: After the user is logged in or navigates to the "Search" page
* Scenario:
  1. The page displays a list of available events.
  2. The user scrolls down to explore more available events.
  3. The user selects an event and enters the 'Event Info' page.
* Exception:
  1. No available event at the moment.
* Acceptance test:
  1. Given that a user wants to see what events are available when the user navigates to the "Search" page, then a list of new available events should be shown on the page.  
  2. Given that a user wants to see the details of a specific event when the user clicks on an event, then the user should be able to navigate to the "Event Info" page.

> As a user who is interested in joining specified events, I want to search for events using keywords, so that I can find events that I want.
* Feature: **Search events**
* Actor: User who wants to explore available events based on their interests
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Search" page.
* Scenario:
  1. The user selects keywords to find matching available events.
  2. The events that matched the keywords are shown.
* Exception:
  1. There is no event available at the moment.
* Acceptance test:
  1. Given that a user wants to find a specific event, when the user selects keywords of interest, the system will filter and show matching events on the display.
  2. Given that the user found an event he or she is interested in when the user clicks on an event among the search results, then the user is redirected to the “Event Info” page.

### Event Info Page [PARTICIPANT]
> As a user who would like to join an event, I want to see the details of an event and apply to join, and then I can become a participant in the event.
* Feature: **View the details of an event and apply for joining**
* Actor: User who wants to view the detailed info of a certain event and join the event
* Precondition: The user is logged in.
* Trigger: The user clicks on an event in the "Search" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, and other descriptions.
  2. The user scrolls to the bottom of the page and clicks on the "Apply" button to join the event.
  3. The user fills in name and contact details as prompted, and clicks on the "Apply" button to send the application.
* Exception:
  1. The user does not fill in all the fields as required.
  2. The user is the organizer of the event.
* Acceptance test:
  1. Given that the user wants to apply for an event when the user clicks on the "Apply" button, then the user will be required to fill in name and contact details.
  2. Given that the user needs to fill in the information, when the user fills in all the details and clicks on the "Apply" button, the "Application Successful" message is shown, and the user is redirected to the "Events" page.

> As a user who wants to withdraw from an event, I want to cancel the joined event, so I can remove my application from the event.
* Feature: **Cancel a joined event**
* Actor: User who wants to withdraw from an upcoming event
* Precondition: The user is logged in and has joined an upcoming event.
* Trigger: The user clicks on an event on the "Events" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, and other descriptions.
  2. The user scrolls to the bottom of the page and clicks on the "Cancel event" button to redraw the event.
  3. The user is asked to confirm the cancellation and clicks on the “Yes” button to confirm cancellation.
  4. A "Canceled success" message is shown, and the user is redirected to the "Events" page.
* Exception:
  1. The user is the organizer of the event.
* Acceptance test:
  1. Given that the user wants to withdraw from the event when the user clicks on the "Cancel event" button, then the user will be asked again for cancellation confirmation.
  2. When the user clicks on the "Yes" button, the "Cancelled success" message is shown, and the user is redirected to the "Events" page.
  3. Else, when the user clicks on the “No” button, then the user will stay on the “Event Info” page.

### Event Info Page [ORGANIZER]
> As a user who cannot host the event created, I want to delete the hosted event, so that I can remove the event from the list of “My events”.
* Feature: **Delete an event**
* Actor: User who wants to delete an upcoming event
* Precondition: The user is logged in and is the organizer of the event.
* Trigger: The user clicks on an event on the "Profile" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, and other descriptions.
  2. The user scrolls to the bottom of the page and clicks on the "Delete" button to delete the event.
  3. The user is asked to confirm the deletion and clicks on the “Yes” button to confirm.
  4. An "Event deleted" message is shown, and the user is redirected to the "Profile" page.
* Exception:
  1.  None
* Acceptance test:
  1. Given that a user wants to cancel the event hosted, when the user clicks on the "Delete" button, the user will be asked again for confirmation.
  2. When the user clicks on the "Yes" button, the "Event deleted" message is shown, and the user is redirected to the "Profile" page.
  3. Else, when the user clicks on the “Nothe ” button, then the user will stay on the “Event Info” page.

> As a user who has created an event, I want to see the details of the event, so that I can accept/decline applications.
* Feature: **View the details of an event, decide to accept/ decline**
* Actor: User(organizer) who wants to view the detailed info of an event and decide to accept or decline applications.
* Precondition: The user is logged in and is the organizer of the event.
* Trigger: The user clicks on an event on the "Profile" page.
* Scenario:
  1. The page displays details of an event: title, date, location, number of people, language, other descriptions, and also the information of participants (contacts).
  2. The user clicks on the "Accept" or "Decline" button.
* Exception:
  1. There is no participant in the event.
* Acceptance test:
  1. Given that the user wants to check the participant's list, when the user is on the “Event info” page as an organizer, then the user can see the list of participants and their info respectively.
  2. Given that the user wants to accept or decline applications, when the user clicks on either the "Accept" or "Decline" buttons, the number of participants should be increased/decreased, and the participants will have their event status updated.



### Events Page
> As a user who joined an event, I want to see my upcoming events, so that I can check what events I had joined.
* Feature: **View the joined upcoming events**
* Actor: User who wants to view the list of upcoming events that the user has applied for
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Events" page or is redirected after applying for an event.
* Scenario:
  1. The user clicks on the "Pending Events" tab.
  2. The page displays the list of upcoming events that the user has applied. 
  3. The user clicks on the "Confirmed Events" tab.
  4. The page displays the list of upcoming events that the user has been accepted by the organizer.
* Exception:
  1. The user does not have any upcoming events.
* Acceptance test:
  1. Given that a user wants to see his or her joined events when the user clicks on the "Pending Events" or "Confirmed Events" tab, the user can view the list of events that have been applied or accepted.


### Event Creation Page
> As a user who wants to host an event, I can create an event, so that I can find participants who are interested in joining my event.
* Feature: **Create new event**
* Actor: User who wants to organize a new event
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Event Creation" page by clicking on the “+” button.
* Scenario:
  1. The page displays a form for creating a new event.
  2. The user fills in required details such as title of event, date, location, number of people, etc.
* Exception:
  1. The user does not fill in all required fields.
* Acceptance test:
  1. Given the user has filled in all the mandatory fields when the user clicks on the “Create” button, then the user should be redirected to the “Profile” page which shows the event created by the user.
  2. The event created should be added to the available events list which is shown on the “Search” page.


### Profile Page
> As a user who has created event(s), I want to check the events that I have created so that I have an overview of my events.
* Feature: **View events created**
* Actor: User(organizer) who wants to view the event(s) created
* Precondition: The user is logged in.
* Trigger: The user navigates to the "Profile" page.
* Scenario:
  1. The page displays a list of events created by the user.
  2. The user clicks on the event and navigates to the “Event Info” page.
* Exception:
  1. The user does not create any event yet.
* Acceptance test:
  1. Given the user wants to see events created by oneself when the user opens the "Profile" page, the user can see an overview of all events that are created by the user.

## Non-functional requirements
* **Scalability**: At any time, 100 users can be logged in. 100 events can be created and joined. 
* **Security**: Customer data will be encrypted when stored and will not be accessible to third parties without customers consent. 
* **Response Time**: Various actions such as creating, joining, and loading an event should be happened no more than 10 seconds.

## User Interface Requirements
### Sign-up Page
A new user can register a new account via the Sign Up page. This page includes these sections:
* Name
* Email
* Password
* Password confirmation
* Uploading their own avatar
After the user registers successfully, it will navigate to the search Page.

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/RegisterFlow.png]]

### Log-in Page

Registered user can access their accounts through the Login Page by entering their email and password. If the provided email and password are correct, they will be redirected to the search page. In case of incorrect login credentials, a notification indicating the login failure will be shown along with pertinent information. If the user doesn't have an account yet, the user can click to Sign up for redirect to the Sign Up page.

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/LoginFlow.png]]

### Search Page

After the user is logged into and redirected to the search page, the search page displays a lists of available events and summary information of the event. User can scrolls down to explore more available events. The user can also search the events based on different criteria. They can modify these parameter via the customize button. It will redirect to the view for changing different criteria including languages (English, Korean, etc), Time (all, morning, afternoon), Price (Only Free Events or not), Location. When user click to the Apply button, it will return the list of events based on filtering parameter.

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/HomeScreen.png]]

### Event Info Page (Participant & Organizer)

After user clicks on the event in the Search page, this event info page displays details on an event including title, date, location, number of people, language, and other descriptions of the event. The user scrolls to the bottom of the page and clicks on the Apply button for registration. Then, user need to fill in the contact details (contact, message) to organizer and click the Apply button to send their registration. Finally, it will shows a view to confirm that application is sent successfully. By clicking into each event, it displays the details of the event including title, date, location, number of people, language, and other descriptions. The user can scroll down to check these information and approve the approve the application from who has registered the event. In addition, the user can click to the Delete button at the bottom if they want to delete the event. Then, it will re-direct to the view for asking their confirmation if they want to delete the event. Finally, it will shows a view to confirm that event is deleted successfully.

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/EventView.png]]

### Event Page 

This page displays a list of upcoming events that are registered by user. The user navigates to the Event page after applying for an event. The user can see the list of upcoming events in two types including Pending events (still need approve from the organizer) and Confirmed events (already approved from the organizer).

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/EventsHome.png]]

### Event Creation Page 

The user can visit this page via the '+' button at the bottom or redirect from the profile page when the user doesn't organize any event. This page displays a form for creating a new event. They can select some of beautiful icons for event and fill in the event name, event number, date, time, duration, language, price, location and description. Then, they click on 'create' for creating the event and it will show a confirmation view of creating event. Finally, it will shows a view to confirm that event is created successfully.

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/CreateEventFlow.png]]

### Profile Page

The user (organizer) who wants to view the events created can visit this page via the profile button at the bottom of the app. This page displays a list of events created by this user with some information including event name, languages, time, number of people, and location. When the user wants to view more detailed information, it will re-direct to the event info page (organizer) for viewing these information for each event.

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/Profile.png]]
