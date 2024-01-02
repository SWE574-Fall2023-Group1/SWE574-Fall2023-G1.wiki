This software is **dockerized** and **deployed**.

The project is ready and deployed on a GCP Virtual Machine. Also, one can clone the main branch of the repository. By the help of dockerization one can run the whole project locally. When deploying the project with docker the project creates 3 different containers for backend, frontend and database.

Project dockerization is orchestrated by docker-compose 3.7 version.
After dockerization there are 3 containers we have.
* Backend Container:
  * Based on python:3.11-slim-buster image
  * Installs required packages via requirements.txt
  * Copies necessary folders/files
  * Runs migrate and runserver commands
* Frontend Container:
  * Based on node:18-buster-slim image
  * Copies necessary folders
  * Installs necessary packages via npm install command
  * Runs npm start command
* Database Container:
  * Based on postgis/postgis:15-3.4 image

- docker-compose.yml URL: https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/blob/main/docker-compose.yml
- Backend Dockerfile URL: https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/blob/main/backend/Dockerfile
- Frontend Dockerfile URL: https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/blob/main/backend/frontend/Dockerfile

### Instructions for local development

#### Prerequisites

* git - [Installation](https://git-scm.com/downloads)
* make - [Linux/Mac](https://formulae.brew.sh/formula/make) - [Windows](https://scoop.sh/#/apps?q=make)
* Docker - [Linux](https://docs.docker.com/desktop/install/linux-install/) - [Mac](https://docs.docker.com/desktop/install/mac-install/) - [Windows](https://docs.docker.com/desktop/install/windows-install/)
* Docker Compose

#### Run script

```shell
git clone https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1.git
cd SWE574-Fall2023-G1
make
make up
```

### Deployment

#### URL

* http://34.66.132.236:3000/

#### System Design

![system-design](https://github.com/SWE574-Fall2023-Group1/SWE574-Fall2023-G1/assets/23168063/5a7ad067-7026-43e0-810f-59ef3ba3d346)

#### UML Diagram

The following UML diagram illustrates the system's current architecture. Further diagrams will be made available as changes are made to the system.



```
+-----------------+           +----------------------+
|      User       |           |     Location         |
+-----------------+           +----------------------+
| id: int         |           | id: int              |
| username: str   |           | name: str            |
| email: str      |           | point: PointField    |
| creation_date:  |           | line: LineStringField|
|   DateTimeField |           | polygon: PolygonField|
| biography: str  |           | circle: PointField   |
| profile_photo:  |           | radius: DecimalField |
|   ImageField    |           +----------------------+
| followers: M2M  |
+-----------------+




        
+------------------+
|   StoryImage     |
+------------------+
| id: int          |
| image: ImageField|
+------------------+



+-----------------+
|      Tag        |
+-----------------+
| id: int         |
| name: str       |
| wikidata_id: str|
| description:    |
|   TextField     |
| label: str      |
+-----------------+
        M
        |
        |
        1
+-----------------+           +----------------------+
|     Story       |           |     Comment          |
+-----------------+           +----------------------+
| id: int         |1         M| id: int              |
| author: FK(User)|-----------| comment_author: FK   |
| title: str      |           |   User               |
| content:        |           | story: FK(Story)     |
|   RichTextField |           | text: TextField      |
| creation_date:  |           | date: DateTimeField  |
|   DateTimeField |           +----------------------+
| story_tags: M2M |
| location_ids:M2M|
| date_type: str  |
| season_name: str|
| start_year: int |
| end_year: int   |
| decade: int     |
| year: int       |
| date: DateTime  |
| start_date:     |
|   DateTimeField |
| end_date:       |
|   DateTimeField |
| include_time:   |
|   BooleanField  |
| likes: M2M(User)|
+-----------------+
        1
        |
        M
+-----------------+
|    Activity     |
+-----------------+
| id: int         |
| user: FK(User)  |
| activity_type:  |
|   str           |
| date: DateTime  |
| target_user:    |
|   FK(User, NU)  |
| target_story:   |
|   FK(Story, NU) |
| viewed: bool    |
+-----------------+
        1
        |
        M
+-----------------+
| StoryRec.       |
| Recommendation  |
+-----------------+
| id: int         |
| story: FK(Story)|
| user: FK(User)  |
| related_stories:|
|   M2M(Story)    |
| location_related|
|   : bool        |
| time_related:   |
|   bool          |
| content_related:|
|   int           |
| tag_related:    |
|   bool          |
| show_count: int |
| has_been_shown: |
|   bool          |
| points: float   |
+-----------------+

```