[HighLevelDesign]: https://drive.google.com/uc?export=download&id=1-SBhylnXJkLCWbjDhdjtZ7hUK_iVEY6j

# Design
## 1. Introduction
The wiki describes the design of the WikiNote. WikiNote provide the user the different UX of the wiki/note for personal business and life usage.
### A. UseCase
#### In Scope
* **User** login the page as the user.
* **User** could give the permission to any other users to view/edit his created pages. (?)
* **User** create the new page using the MediaWiki format.
* **User** edit the existing page.
* **User** view the created pages by different modes.
* **User** view the single created page.
* **Service** return the corresponding data accordingly.
* **Service** is distributed. ?
* **Service** has high availabilities. ?
* **Service** has the scalable database for user's usage. ?
#### Out of Scope
* **Service** has exposed API for the other users.
### B. Assumption and Constraints
* State assumptions:
* 1. 5000 users
* 2. 20:1 read/write ratio
* Calculated state:
* 1. 100 pages created by the user per month.
* 2. 10000 pages viewed by the user per month.
## High Level Design
![alt text][HighLevelDesign]
### Components
#### 1. Web Server
##### Public deploy options
We can deploy the app through the public service. (of course not free)
http://flask.pocoo.org/docs/1.0/deploying/#hosted-options
##### Self hosted options
http://flask.pocoo.org/docs/1.0/deploying/#self-hosted-options

Ideally the project should be compatible with the both options. However, considering the scale of the project, I'd choose to apply to the self-hosted option first with using Gunicorn which is suggested by Flask too.

#### 2. Web App
Here we chose the flask framework
##### Front End Layer
The front end is rendered by flask templates.Ideally we should have the following front end pages:
* Base: Having the sidebar and the basic web frame work.
* View: Inherited from the base page for clients to view the single content.
* Edit: Inherited from the base page for clients to edit the page.
* Login related: page templates for client to do the related login process.
* Explore related: pages template for client to search and overview. 
##### Back End layer
* View APIs: retrieves the contents from the database in different phases.
* Edit APIs: edit the content in the data base from the different phases.
* Authorization related APIs: authorize the user to do allowed operations.
* Search/Explore APIs: allow the user to do corresponding operations. 
#### 3. Authorization
Here, I'd like to chose to use two third party sign-in helper:
* Google: https://developers.google.com/identity/sign-in/web/sign-in
* Wechat: https://open.wechat.com/cgi-bin/newreadtemplate?t=overseas_open/docs/mobile/login/guide#login_guide

#### 4. Database
##### Requirements
* **Put** an user's information
* **Put** the content for the wiki.
* **Put** related information data for the content (Categories, permissions etc.)
* **Get** users' information
* **Get** the single entry for one content.
* **Get** a list of entries for some criteria.

##### Option.1 SQL (Relational Data)
###### Major Objects
Users, Contents, Permission, Categories, Tags
###### Tables
* Users
* Contents
* Contents related tables(tags, categories, views, etc....)
* Permissions
##### Option.2 Non SQL (Preferred)
###### Documents
* User documents
* Content documents
* Folder documents

#### 5. Logging, configuration and messaging management.
For all of those features flask supplies a lot of built in features which could help me to do it easily.
##### Login/Auth
* **Flask-Login** https://flask-login.readthedocs.io/en/latest/
* **Flask-Principal** https://pythonhosted.org/Flask-Principal/
##### Logging
* http://flask.pocoo.org/docs/dev/logging/
##### Messaging Flashing
* http://flask.pocoo.org/docs/0.12/patterns/flashing/


