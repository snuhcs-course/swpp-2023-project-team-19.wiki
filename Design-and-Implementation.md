## Document Revision History

| Version | Date | Description |
| -------- | ------- | ------- |
| [Rev 1.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/670574620e7f575828957e4bea778c2d5ab2c8b8) | 2023-10-08 | Initial version |
| [Rev 2.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/fdad7bd7ba25e668c7591f5b4900a5afc10c4e5d) | 2023-10-22 | Updated view for login, signup and event creation page. Updated frontend class diagram. |
| [Rev 3.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/87541c7378d9f549384242711ec0e582ff64b91c) | 2023-11-05 | Updated frontend relation diagrams, system architecture, updated the DB diagram, backend API & Moving the Views part to Requirements and Specifications |
| [Rev 4.0](https://github.com/snuhcs-course/swpp-2023-project-team-19/wiki/Design-and-Implementation/feaa76bac88365068f1e461389cfa22381e97fbf) | 2023-11-19 | Updated the DB diagram, backend API, external API | 
| Rev 5.0 | 2023-12-03 | Updated the System Architecture diagram, external API | 
# 1. System Architecture
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-19/assets/113524113/5f948ecb-dc01-4400-9769-4605542eab4e" width=80% height=80%>


The provided diagram illustrates the system architecture for the application "GatherNow."

The user interface components, like the page views, will be created using Java within Android Studio. The backend infrastructure, including the backend server, is deployed on Azure server. For data storage, the system relies on MySQL, with the database deployed on Azure Database for MySQL - Flexible Server at https://dbgathernow.mysql.database.azure.com/. Additionally, external services, such as Naver Map and Papago Translate service, will be integrated to offer location-based and address translation services to users.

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
[Full frontend relation](https://miro.com/app/board/uXjVNNTnb2s=/)
#### Authentication
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/GatherNow%20Frontend%20Diagram%20-%20authentication.jpg" width=100% height=100%>

#### Home
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/GatherNow%20Frontend%20Diagram%20-%20Home.jpg" width=70% height=70%>

#### Event Creation
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/GatherNow%20Frontend%20Diagram%20-%20Event%20Creation.jpg" width=60% height=60%>

#### Event Info
![](https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/GatherNow%20Frontend%20Diagram%20-%20Event%20Info.jpg)

#### EventHome
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/GatherNow%20Frontend%20Diagram%20-%20Events.jpg" width=30% height=30%>

#### Profile
<img src="https://github.com/snuhcs-course/swpp-2023-project-team-19/blob/main/docs/images/GatherNow%20Frontend%20Diagram%20-%20Profile.jpg" width=30% height=30%>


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
| api/application/by_user/:user_id/ | Retrieve a list of application based on user id | x | x | x |
| api/application/one/:pk | Retrieve an application detail | x | Update an application detail | Delete an application detail |
| api/application/by_event/:event_id | Retrieve list of applications by user_id (applicant) | x | x | Delete applications by event id
| api/application/check/:user_id/:event_id | Check whether user has applied for this event or not | x | x | Delete application |
| api/application/accept/:application_id | x | Update request status in application | x | x | x |

# 3. Implementation Details
## 3.1 External API
### Naver Map API
#### Documentation Link: [Naver Map API Documentation](https://www.ncloud.com/product/applicationService/maps)

We conducted research on various map services APIs and ultimately decided to use the Naver Map API. The reason for this choice was that it provides high-quality map services in Korea and offers a wide range of features for mobile applications, making it easy to use for foreigners when using map services. Thus, it's most suitable map service for our application.

In our application, we used two services including [Mobile Dynamic Map Android SDK](https://guide.ncloud-docs.com/docs/en/maps-android-sdk) and [Reverse Geocoding API](https://guide.ncloud-docs.com/docs/en/maps-reversegeocoding-api)

#### [Mobile Dynamic Map Android SDK](https://guide.ncloud-docs.com/docs/en/maps-android-sdk)
Mobile Dynamic Map Android SDK is a development tool for Android mobile devices. It provides various classes and methods that allow users to utilize NAVER Maps in their apps.

With the Mobile Dynamic Map Android SDK, organizers can easily visualize and select the correct event location on a map, when they create a new event. On the other hand, participant can also see the exact location on the map, so they can go to the event easily beside the event location address.

#### [Reverse Geocoding API](https://guide.ncloud-docs.com/docs/en/maps-reversegeocoding-api)
Reverse Geocoding API is a service provided by NAVER Maps, which allows users to convert map coordinate values into address information such as lot number, street name, jurisdiction, and administrative district. This service utilizes the HTTP GET method and is available in REST format.

As the organizer chooses the location for their event on a map, we have implement a feature that allows them to pick the location. Normally, this feature returns the latitude and longitude of the selected location. In addition, we have improved this feature by incorporating the Reverse Geocoding API. This API automatically converts the selected latitude and longitude coordinates into useful address information such as city, district, and wards. To enhance user experience, we also allow organizer adding more information to the address information which can be missed from the service API, for example, building number, room number, etc. 

### Papago Text Translation API
#### Documentation Link: [Papago Text API Documentation](https://guide.ncloud-docs.com/docs/en/papagotranslation-api)
Papago Text Translation API is integrated into the app to translate the address to English address so that it is more readable for people who does not know Korean language. Since Naver Map API is not offering English address, translation API is chosen to translate the Korean address. However, the address might be inaccurate due to the translation, hence we implemented the linkage between our app to Naver Map to ensure the user can find the correct location of the events. The user will be redirected to Naver Map directly when they click on the location address showed in the app so that they can find the event location easily. 


# 4. Testing Plan

### Unit testing
For every component and module, we wrote the unit test and used the testing framework for automatically testing the code coverage. We will create, run the automatically testing in Android Studio and get the analyze result and also doing Django unit test for back-end side. 
The analyze result would be achieved at least 90% for unit testing.

### Frontend Testing
This project has configured the setting for unit testing for implementing unit testing on frontend side. We configured mockito for unit testing and espresso for instrumented test in this project. 

### Backend Testing
Currently, the test for each app is written in `tests.py` in each app directory. Thus, we have
- `backend/users/tests.py` This is the test for user app
- `backend/events/tests.py` This is the test for event app
- `backend/applications/test.py` This is the test for event applications

To run the test, you can use the following command:
```
coverage run manage.py test backend users events applications
```

To check the coverage of the test, you can use the following command:
```
coverage report
```

Our goal was to ensure that our unit tests cover at least 90% of our backend code. Through diligent testing practices, we have exceeded this goal, reaching a coverage percentage of 95%. This high level of coverage assures the robustness and reliability of our backend services.


### Functional testing
Each API will be tested independently to make sure it processing well. We will create mock data for users, and events for functional testing via Postman.

### Acceptance & integration testing
We will produce the integration testing to ensure that the components of the system work well together. We will also invite 10 international students living in South Korea to try out our app and ask for their testimony. 