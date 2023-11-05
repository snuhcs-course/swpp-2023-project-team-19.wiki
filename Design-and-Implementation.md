## Document Revision History

| Version | Date | Description |
| -------- | ------- | ------- |
| [Rev 1.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/670574620e7f575828957e4bea778c2d5ab2c8b8) | 2023-10-08 | Initial version |
| [Rev 2.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/fdad7bd7ba25e668c7591f5b4900a5afc10c4e5d) | 2023-10-22 | Updated view for login, signup and event creation page. Updated frontend class diagram. |
| Rev 3.0 | 2023-10-30 | Updated system architecture, updated the DB diagram, backend API & Moving the Views part to Requirements and Specifications |

# 1. System Architecture
[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/System_architecture.png]]

The provided diagram illustrates the system architecture for the application "Gather Now."

The user interface components, like the page views, will be created using Java within Android Studio. The backend infrastructure, including the backend server, is deployed on Azure server. For data storage, the system relies on MySQL, with the database deployed on Azure Database for MySQL - Flexible Server at https://dbgathernow.mysql.database.azure.com/. Additionally, external services, such as Naver Map and Korea Address Search, will be integrated to offer location-based services to users.

# 2. Class Diagrams and Data Models
## 2.1 Database Models

![DBModel](https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/DB_Diagram.png)

| Model | Description |
| ------- | ------- | 
| User | This table is designed to store the information of users |
| Event | This table is designed to store the detailed information of events |
| Application | This table is designed to store the registration of user for each event and establishes a relationship with both the Users and Events tables for managing each registration to a specific user and event |

## 2.2 Frontend Design
### **Frontend Components**

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/Frontend_components.png]]

Frontend Algorithms:

1. signUp
   * `onClickSignupButton(email: string, password: string)`: Create a new user. If an email already exists or the email/password does not satisfy requirements, notify user to re-enter email/password. If sign up is successful, redirect to the search home page.

2. login
   * `isLoggedIn()`: Check if user is logged in.
   * `onClickLoginButton(email: string, password; string)`: User login with email and password. If email and password do not match with any user, notify user that login is failed. If lofin is successful, redirect to home page.
   * `onClickSignUpButton()`: Redirect to sign up page.

3. header

4. bottom_tab
   * `onClickSearchButton()`: Redirect to home page.
   * `onClickCreateButton()`: Redirect to create event page.
   * `onClickEventButton()`: Redirect to event home page.
   * `onClickProfileButton()`: redirect to profile home page.

5. searchHome
   * `onClickFilterButton()`: Open the filter tab.
   * `onClickEventIcon()`: Open the postApply page.

6. eventIcon
   * `onClickEventIcon()`: Redirect to corresponding post apply page.

7. eventCreate
   * `isLoggedIn()`: Check if user is logged in.
   * `onClickPostButton()`: Create post with data input by user. Notify user when required fields are empty. Confirm with user whether if they want to create the event If create is successful, show create successful message.

8. eventApply
   * `onClickApplyButton()`: Redirect to postApply page which has form for creating event to let user input event details.

9. eventJoined
   * `onClickCancelButton()`: Cancel application of the user. If cancellation is successful, show cancelled successful message.

10. eventDetail
    * `onClickDeleteButton()`: Delete event that was created by the user. If deletion is successful, show deleted successful message.

11. createSuccessful
    * `onClickExitButton()`: Redirect to profile home page.

12. applicationForm
    * `onClickSendApplication()`: Send application with data input by user to the host of the event. Notify user when required fields are empty. If send is successful, show application successful message.

13. applicationList
    * `onClickAcceptButton()`: Host accept the participant to the event. Status of participant will change from pending to confirmed.
    * `onClickDeclineButton()`: Host decline the participant to the event. Status of participant will change from pending to decline. Event will be removed from the participant's pending event list.

14. application

15. applicationSuccesssful
    * `onClickExitButton()`: Redirect to event home page.

16. eventHome
    * `isLoggedIn()`: Check if user is logged in.
    * `onClickPendingButton()`: Show corresponding pending event(s).
    * `onClickConfirmedButton()`: Show corresponding confirmed event(s)
    * `onClickEventIcon()`: Redirect to corresponding joinedEvent page.

17. joinedEventCancel
    * `onClickExitButton()`: Redirect to event home page.

18. profileHome
    * `isLoggedIn()`: Check if user is logged in.
    * `onClickEventIcon()`: Redirect to corresponding postDetail page.
    * `onClickLogoutButton()`: Log user out and redirect to Login page.

19. hostedEventCancel
    * `onClickExitButton()`: Redirect to profile home page.

20. filter
    * `onClickSearchButton()`: Redirect to search home page with event result matching the filter chosen by user.
 

### **Frontend Relations**

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/Frontend_class_diagram.png]]

## 2.3 Backend

# 3. Implementation Details
## 3.1 External API

# 4. Testing Plan

# Design Details

## DB Model




## Backend

### Backend API 

| API | GET | POST | PUT | DELETE |
| -------- | ------- |------- |------- |------- |
| api/signup | x | Create a new user account |  x | x | 
| api/login | x | Authenticate and log in a user  | x | x | 
| api/logout| x | Log out the currently authenticated user | x | x |
| api/userinfo/:user_id| Get user information based on the provided user_id | x | x | x |
| api/events/ | Retrieve a list of events | Add a new event into the event lists which is used at Create Event page | x | x | 
| api/events/by_user/:user_id/ | Retrieve a list of events based on the user_id which is used at Profile page | x | x | x |
| api/events/by_organizer/<int:user_id/ | Retrieve a list of events based on the user_id which is used at myEvent page | x | x | x |
| api/search/:parameter | Retrieve a list of available events based on the user parameter | x | x | x |
| -------- | ------- |------- |------- |------- |
| api/upcomingevents/:user_id | Retrieve a list of upcoming events based on the user id | x | x | x |
| api/upcomingevents/status/:event_id | Retrieve status of an upcoming event info with specified event id (pending events/ confirmed events) | x | x | x |
| api/eventinfo/map | Retrieve a map for an event by querying an external service | x | x | x |
| api/deleteevent | x | x | x | Delete a specified event based on the organizer's request |
| api/cancelpartipation | x | x | x | Remove an event from a user's event list (participant) |
| api/approve/:event_id/:user_id | x | x | Approve a participant's registration from the organizer's side | x |
| api/reject/:event_id/:user_id | x | x | Reject a participant's registration form from the organizer's side | x |


### External API
* Naver Map API [https://navermaps.github.io/maps.js.ncp/docs/index.html](https://navermaps.github.io/maps.js.ncp/docs/index.html)
* 주소기반산업지원서비스 [https://business.juso.go.kr/addrlink/openApi/apiExprn.do](https://business.juso.go.kr/addrlink/openApi/apiExprn.do)

# Testing Plan 

## Unit testing
For every component and module, we will write the unit test and use the testing framework for automatically testing the code coverage. We will create, run the automatically testing in Android Studio and get the analyze result and also doing Django unit test for back-end side. 

The analyze result would be achieved at least 80% for unit testing.

## Functional testing
Each API will be tested independently for make sure it processing well. We will create a mock data for users, and events for functional testing. 

## Acceptance & integration testing
We will produce the integration testing to make sure that components of the system working well together. 


