## Document Revision History

| Version | Date | Description |
| -------- | ------- | ------- |
| [Rev 1.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/670574620e7f575828957e4bea778c2d5ab2c8b8) | 2023-10-08 | Initial version |
| [Rev 2.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/fdad7bd7ba25e668c7591f5b4900a5afc10c4e5d) | 2023-10-22 | Updated view for login, signup and event creation page. Updated frontend class diagram. |
| [Rev 3.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/87541c7378d9f549384242711ec0e582ff64b91c) | 2023-11-05 | Updated system architecture, updated the DB diagram, backend API & Moving the Views part to Requirements and Specifications |
| Rev 4.0 | 2023-11-19 | Updated the DB diagram, backend API, external API | 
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

### **Frontend Relations**

[[https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/Frontend_class_diagram.png]]

### Frontend Algorithms:

1. SignUpActivity
   - `onSignUp(email: string, password: string)`: Create a new user. If an email already exists or the email/password does not satisfy requirements, notify user to re-enter email/password. If sign up is successful, redirect to the search home page.
   - `onUploadProfilePicture()`: User select their own avatar for uploading image


2. LoginActivity
   - `isLoggedIn()`: Check if user is logged in.
   - `onClickLoginButton(email: string, password; string)`: User login with email and password. If email and password do not match with any user, notify user that login is failed. If lofin is successful, redirect to home page.
   - `onClickSignUpButton()`: Redirect to sign up page.

3. Header

4. FragHome
   - `onNavigationItemSelected(): Redirect to eventSearch/ eventCreatActivity/ eventHome/ profileHome

5. EventSearch
   - `onClickFilterButton()`: Open the filter tab.
   - `onClickEventIcon()`: Open the postApply page.

6. EventCardView
   - `onClickEventIcon()`: Redirect to corresponding post apply page.

7. EventCreateActivity
   - `isLoggedIn()`: Check if user is logged in.
   - `onClickCreateButton()`: Create post with data input by user. Notify user when required fields are empty. Confirm with user whether if they want to create the event If create is successful, show create successful message.
   - `onClickUploadImgButton()`: User can select their own event image from their device.


8. EventInfo
   - `onRegisterEvent()`: Redirect to the Application Form.
   - `onViewApplicants()`: View the number of users that registered this event. 
   - `onDeleteEvent()`: Delete event from the database. 
  

9. EventJoined
   * `onClickCancelButton()`: Cancel application of the user. If cancellation is successful, show cancelled successful message.

10. EventDetail
    * `onClickDeleteButton()`: Delete event that was created by the user. If deletion is successful, show deleted successful message.

11. CreateSuccessful
    * `onClickExitButton()`: Redirect to profile home page.

12. ApplicationForm
    * `onSendApplicationEvent()`: Send application with data input by user to the host of the event. Notify user when required fields are empty. If send is successful, show application successful message.

13. ApplicationList
    * `onClickAcceptButton()`: Host accept the participant to the event. Status of participant will change from pending to confirmed.
    * `onClickDeclineButton()`: Host decline the participant to the event. Status of participant will change from pending to decline. Event will be removed from the participant's pending event list.

14. Application

15. ApplicationSuccessful
    * `onClickExitButton()`: Redirect to event home page.

16. EventHome
    * `isLoggedIn()`: Check if user is logged in.
    * `onClickPendingButton()`: Show corresponding pending event(s).
    * `onClickConfirmedButton()`: Show corresponding confirmed event(s)
    * `onClickEventIcon()`: Redirect to corresponding joinedEvent page.

17. JoinedEventCancel
    * `onClickExitButton()`: Redirect to event home page.

18. ProfileHome
    * `isLoggedIn()`: Check if user is logged in.
    * `onClickEventIcon()`: Redirect to corresponding postDetail page.
    * `onClickLogoutButton()`: Log user out and redirect to Login page.

19. HostedEventDelete
    * `onClickExitButton()`: Redirect to profile home page.

20. Filter
    * `onClickSearchButton()`: Redirect to search home page with event result matching the filter chosen by user.

## 2.3 Backend

### Backend Function & API Endpoint URL

| API | GET | POST | PUT | DELETE |
| -------- | ------- |------- |------- |------- |
| api/signup | x | Create a new user account |  x | x | 
| api/login | x | Authenticate and log in a user  | x | x | 
| api/userinfo/:user_id | Get user information based on the provided user_id | x | x | x |
| api/useravatar/:user_id | Get user avatar source | x | x | x | 
| api/events/ | Retrieve a list of events | Add a new event into the event lists which is used at Create Event page | x | x | 
| api/events/by_user/:user_id/ | Retrieve a list of events based on the user_id which is used at Profile page | x | x | x |
| api/events/one/:pk | Get list of event | x | Update event information | Delete an event |
| api/events/by_id/:user_id/ | Retrieve a list of events based on the user_id which is used at myEvent page | x | x | Delete an event by id |
| api/application/ | Retrieve a list of all applications | User can create a new application | x | x |
| api/application/one/:pk | Retrieve an application detail | x | Update an application detail | Delete an application detail |
| api/application/by_event/:event_id | Retrieve list of applications by user_id (applicant) | x | x | Delete applications by event id
| api/application/check/:user_id/:event_id | Check whether user has applied for this event or not | x | x | Delete application |
| api/application/accept/:application_id | x | Update request status in application | x | x | x |
| api/search/:parameter | Retrieve a list of available events based on the user parameter | x | x | x |
| api/eventinfo/map | Retrieve a map for an event by querying an external service | x | x | x |

# 3. Implementation Details
## 3.1 External API
- Naver Map API [https://navermaps.github.io/maps.js.ncp/docs/index.html](https://navermaps.github.io/maps.js.ncp/docs/index.html)
- 주소기반산업지원서비스 [https://business.juso.go.kr/addrlink/openApi/apiExprn.do](https://business.juso.go.kr/addrlink/openApi/apiExprn.do)

# 4. Testing Plan

### Unit testing
For every component and module, we will write the unit test and use the testing framework for automatically testing the code coverage. We will create, run the automatically testing in Android Studio and get the analyze result and also doing Django unit test for back-end side. 
The analyze result would be achieved at least 90% for unit testing.

### Frontend Testing
This project has configured the setting for unit testing for implementing unit testing on frontend side. We configured mockito and espresso for project.



### Backend Testing
Currently, the test for each app is written in `tests.py` in each app directory. Thus, we have
- `backend/users/tests.py` This is the test for user app
- `backend/events/tests.py` This is the test for event app
- `backend/applications/test.py` This is the test for event applications

To run the test, you can use the following command:
```
coverage run manage.py test users events
```

To check the coverage of the test, you can use the following command:
```
coverage report -m
```
When writing the unit test, we should cover the test at least 90%. Until now, the users and events have already implemented unit testing with coverage of 95% as [PR#29](https://github.com/snuhcs-course/swpp-2023-project-team-19/pull/29)


### Functional testing
Each API will be tested independently to make sure it processing well. We will create mock data for users, and events for functional testing via Postman.

### Acceptance & integration testing
We will produce the integration testing to ensure that the components of the system work well together. We will also invite 10~20 international students to try out our app and ask for their testimony. 