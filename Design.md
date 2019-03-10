[HighLevelDesign]: https://drive.google.com/uc?export=download&id=1-SBhylnXJkLCWbjDhdjtZ7hUK_iVEY6j

# Design
## 1. Introduction
The wiki describes the design of the WikiNote. WikiNote provide the user the different UX of the wiki/note for personal business and life usage.
### A. UseCase
#### In Scope
* **User** login the page as the user.
* **User** could give the permission to any other users to view/edit his created pages.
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
#### 2. Web app
##### Front End Layer
The front end is rendered by flask templates.Ideally we should have the following front end pages:
* Base: SIDE BAR AND THE BASIC WEB FRAME
* View: INHENRITED FROM THE BASE SUIT FOR VIEWING THE CONTENT
* Edit: INHENRITED FROM THEBASE ADJUSTED TO SHOW THE EDITING PAGE
* Login: INHENRITED FROM THE BASE SHOWS THE LOGIN PAGE.
#### 3. Authorization
#### 4. Database



