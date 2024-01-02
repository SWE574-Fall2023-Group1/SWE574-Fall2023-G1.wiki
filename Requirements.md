The followings are a list of functional and non-functional requirements that specify the application, including a glossary that defines important terminology. Note that these are subject to change at this stage.


###  Glossary

- **F:** Functional Requirement 

- **NF:** Non-Functional Requirement

- **S:** Stretch Goal: nice-to-have feature that will be implemented if time allows

- **System:** The application built by the team (web and mobile)

- **User:** Users registered on the system, with their personal profile page

- **New User:** Users not registered on the system yet but willing to register

- **Activity:** Likes, follows and new memories by a member

- **Memory:** A post made on the system that recounts a specific memory with time and location

- **Memory Date:** The date at which the recounted memory took place (can be in form of exact time, exact date, year, decade and season)

- **Creation Date:** The exact time and date at which a member posted the memory on the system

---

###  Functional Requirements

| NO   &nbsp;&nbsp;&nbsp;&nbsp;| REQUIREMENT                                                                                                                                        | STATE             |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| **F-1** | ➡️  **SIGN UP / LOGIN REQUIREMENTS** |  |
| F-1.1 | New users shall register with a unique username and password.                                                                                          | ✅  |
| F-1.2  | Users shall log in with their username and password.                                                                      |  ✅  |
| F-1.3  | The system shall display warning notifications when the user uses wrong credentials while trying to login.                                                                      |  ✅   |
| F-1.4  | The system shall display warning notifications when the user enters non-valid form inputs while registering.                                                                      | ✅   |
| **F-2** | ➡️  **MEMORY REQUIREMENTS**|   |
| F-2.1  | The system shall allow users to create a memory.                                                                                           | ✅ |                                                                                                          | ✅  |
| F-2.2 | The system shall require title, text, semantic tags, location and date for each new memory.                                                                                                                        | ✅  |
| F-2.3 | The system shall allow date entry in the form of decade, year, season, specific date and interval.                                                                                  | ✅ |
| F-2.4 | The system shall allow users to add semantic tags to their memories.                                                                                                               | ✅ |
| F-2.5 | The system shall allow users to add photos to their memories.                                                                                                          | ✅  |
| F-2.6 | The system shall allow users to remove photos from their memories.                                                                                                          | ✅ |
| F-2.7 | The system shall allow users to like a memory.                                                                         |  ✅  |
| F-2.8 | The system shall allow users to unlike a memory.                                              | ✅ |
| F-2.9 | The system shall allow users to edit their memories’ content.                                                                 | ✅  |
| F-2.10  | The system shall allow users to comment on memories.                                                                                        |  ✅ |
| F-2.11 | The system shall allow users to view memories.| ✅  |
| F-2.12 | The system shall allow users to draw shapes on the map for location.| ✅  |
| F-2.13 | The system shall allow users to label semantic tags.| ✅  |
| F-2.14 | The system shall allow users to label location names| ✅  |
| F-2.15 | The system shall allow users to see other's memories on feed page.| ✅  |
| F-2.16 | The system shall allow users to see followings' memories on feed page, if user clicks on "Followings Memories" button.| ✅  |
| F-2.17 | The system shall allow users to edit their memories’ title.                                                                 | ✅  |
| F-2.18 | The system shall allow users to edit their memories’ time.                                                                 | ✅  |
| F-2.19 | The system shall allow users to edit their memories’ tag.                                                                 | ✅  |
| F-2.20 | The system shall allow users to edit their memories’ tag label.                                                                 | ✅  |
| F-2.21 | The system shall allow users to edit their memories’ location.                                                                 | ✅  |
| **F-3** | ➡️  **RECOMMENDATION and ACTIVITY**|  |
| F-3.1 | The system shall recommend memories to members based on their activity.                                                                                                   | ✅  |
| F-3.2 | The system shall recommend following other members based on their activity.                                                                                                 | ✅  |
| F-3.3 | The system shall display activities of the followed users.                                                                                                 | ✅  |
| F-3.4 | Activities shall be sorted by the type such as, like unlike, follow, comment.                                                                                                 | ✅  |
| F-3.5 | The system shall redirect user to the memory detail page when the user clicks on the activity box.                                                                                                 | ✅  |
| **F-4** | ➡️  **PROFILE REQUIREMENTS**|   |
| F-4.1 | The system shall allow users to add a profile photo to their profile.                                                                         | ✅  |
| F-4.2 | The system shall allow users to add a biography to their profile.                                                                                   | ✅  |
| F-4.3 | The system shall allow users to edit their profile photo.                                                                                         | ✅  |
| F-4.4 | The system shall allow users to remove their profile photo.                                                                                         | ✅  |
| F-4.5 | The system shall allow users to edit their biography.                                                                                                    | ✅  |
| F-4.6 | The system shall allow users to see other users' profiles.                                                                                     | ✅  |
| F-4.7 | The system shall display users' created memories.                                                                                     | ✅  |
| **F-5** | ➡️  **SOCIAL REQUIREMENTS**|  |
| F-5.1 | The system shall allow users to follow other users.| ✅  |
| F-5.2 | The system shall allow users to unfollow other users.| ✅  |
| **F-6** | ➡️  **SEARCH REQUIREMENTS**|  |
| F-6.1 | The system shall have a search function that filters memories.| ✅  |
| F-6.2 | The search function shall filter memories by title.                                                                                  | ✅  |
| F-6.4 | The search function shall filter memories by location.                                                                                             | ✅  |
| F-6.5 | The search function shall filter memories by location point with radius.                                                                  | ✅  |
| F-6.6 | The search function shall filter memories by specific date.                                                                                     | ✅  |
| F-6.7 | The search function shall filter memories by interval date.                                                                                    | ✅  |
| F-6.8 | The search function shall filter memories by year.                                                                                              | ✅  |
| F-6.9 | The search function shall filter memories by decade.                                                                                                     | ✅  |
| F-6.10 | The search function shall filter memories by username.                                                                                           | ✅  |
| F-6.11 | The search function shall filter memories by semantic tags.                                                                                                | ✅  |
| F-6.12 | The search function shall filter memories by semantic tag label.                                                                                                | ✅  |
| F-6.13 | The system shall allow users to see search results as a list by creation date sorted | ✅  |
| F-6.14 | The system shall allow users to see search results as a timeline by memory date sorted | ✅  |
| F-6.15 | The system shall allow users to see search results as a timeline by sorting ascending and descending| ✅  |
| F-6.16 | the system shall redirect user to the timeline when the user clicks on the marker on the map.| ✅  |
| F-6.17 | The system shall redirect user to the memory detail page when the user clicks on the memory boxes on the timeline.| ✅  |
| F-6.18 | On the timeline page, the system shall display a photo if there is any on the memory box| ✅  |
| F-6.19 | The system shall allow users to scroll horizontally on the timeline| ✅  |
| F-6.20 | The system shall display the searched location name on the timeline page| ✅  |
---

### NON-FUNCTIONAL REQUIREMENTS
| NO   | REQUIREMENT                                                                                                                                        | STATE             |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| NF-1  | The system shall be available as an Android application.                                                                       | ✅  |
| NF-2  | The system shall be available as a Web application.                                                                          | ✅  |
| NF-3 | The system shall support web browsers such as Google Chrome, Microsoft Edge, and Mozilla Firefox.                                                   | ✅  |
| NF-4 | The system shall be available in English.                                                                                              | ✅  |
| NF-5 | The system shall have at least 99% uptime.                                                                                                         | ✅  |
| NF-6 | The system shall respond in under 5 seconds when there is a new request.                                                                       | ✅  |
| NF-7 | The system shall perform without failure in 98% of memory entries for three weeks.                                                                | ✅  |
| NF-8 | The mean time to restore the system (MTTRS) following a memory entry failure shall not be greater than 5 minutes.                                    | ✅  |
| NF-9 | The error rate of creating a new memory shall not exceed 10%.                                                                                        | ✅  |
| NF-10 | The system shall be integrated with WikiData for the semantic tags.                                                                                        | ✅  |
| NF-11 | The mobile app shall be written Flutter - Dart.                                                                                        | ✅  |
| NF-12 | The backend of the website shall be written with Django- Python.                                                                                        | ✅  |
| NF-13 | The frontend of the website shall be written with React-JavaScript.                                                                                        | ✅  |
| NF-14 | The project will be deployed on Google Cloud Platform .                                                                                        | ✅  |
| NF-15 | The system shall use Postgis for the database.                                                                                        | ✅  |
| NF-16 | The system must be dockerized.                                                                                        | ✅  |
| NF-17  | The system shall be available as a Mobile application.                                                                          | ✅  |
| NF-18  | The system shall has unit tests on backend application.                                                                          | ✅  |
| NF-19  | The system shall has unit tests on web application.                                                                          | ✅  |
| NF-20  | The system shall has unit tests on mobile application.                                                                          | ✅  |
---

### STRETCH GOALS

These are "nice to have" requirements that will be implemented if all the other requirements are met beforehand.

| NO   | REQUIREMENT                                                                                                                                        | STATE             |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| **S-1**  | **FUNCTIONAL**                                                                       |  |
| S-1.1  | The system shall allow members to share posted memories through e-mail.                                                                       |   |
| S-1.2  | The system shall allow members to reblog other members' memories.                                                                          |  |
| S-1.3  | When there is new activity, the system shall send push notifications to members.                                                                          |   |
| **S-2**  | **NON-FUNCTIONAL**                                                                       |  |
| S-2.1 | The system shall provide text to speech support for accessibility.                                                   |  |
| S-2.2 | The system shall provide high contrast text for accessibility.                                                                                               |  |
| S-2.3 | The system shall have dark mode support.                                                                                                           | ✅ |
| S-2.4 | The system shall be available in Turkish.                                                  | |