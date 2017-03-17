# Original College Event Requirements Doc

***

## Requirements
* Web applciation for managing campus events
    * Frontend Framework: AngularJS 1
    * Backend Framework: NodeJS
    * 3rd Party Frontend Tools:
        * Yarn: Package Manager
        * Webpacks: Task Manager
        * Babel: Converts ES6/ES7 syntax to ES5
        * ESLint: Syntax checker
        * Karma: Plugin for Jasmine
        * Jasmine: Unit testing framework
    * 3rd Party Backend Tools:
        * Knex: Defining models
        * Sequelize: Database connection
        * Express: Server
        * Mocha: Unit testing framework
        * Chai: Plugin for Mocha
***

## Problem Space
* Events are created and organized by students
    * Published events work on a CRUD based comment system
    * Interal rating system where all users can rate an events 1-5 stars
    * External rating system (Google/Facebook) where all users can see info through external API endpoints

* Various ways to catagorize events by Registered Student Organizations (RSO)
    * Social
    * Fundraising
    * Tech talks
    * Ect
* Ability to track all weekly events for a specific school
* 3 levels of user permissions
    * Super admin (creates a profile for univiserity)
        * Can create a university profile with:
            * Name
            * Location
                * Name
                * Latitude
                * Longitude
            * Description
            * Number of students
            * Pictures
            * Ect
    * Admin (owns an RSO and may host events)
        * Can create event with:
            * Name
            * Type
                * Social
                * Fundraising
                * Tech talks
                * Ect
            * Event category
            * Description
            * Time
            * Date
            * Location (Uses Google maps)
                * Name
                * Latitude
                * Longitude
            * Contact phone
            * Contact email address
            * Privacy
                * Public
                    * Can be seen by everyone
                    * Show with student permisions
                * Private
                    * Can be seen by the students of the host university
                    * Show with admin permissions
                * RSO Event
                    * Can be seen by only by RSO members
                    * Show with super admin permissions
        * Affiliated with:
            * One university
            * One or more RSO
    * Student (uses application to look up information about events)
        * Can create a new RSO
            * Must have at least 5 other students with the same email domain
            * Must be approved by a super admin
            * One of the students must be promoted to RSO admin
        * Can join an existing RSO
        * Can view events by:
            * Proximity to their current location
            * Manually selecting the university from a list
            * Subscribed RSOs groups

* Database can be populated with feeds from events.ucf.edu
    * RSS
    * XML

***

## Frontend Sturcture
Repo Available [Here](https://github.com/Tresky/event-web)

### Pages:

* index.html
* login.html
* register.html
* recover.html
* university.html
    * university/{id}.html
* university/rso.html
    * university/rso/{id}.html
* university/rso/event.html
    * university/rso/event/{id}.html

***

## Backend Structure
Repo Available [Here](https://github.com/Tresky/event-api)

### Models:
***
#### User
**Attributes:**
* id
* name
* email
* password
* created_at
* updated_at

**Operations**

***
#### University
**Attributes:**
* id
* created_by_user_id
* name
* location_id
* description

**Operations**

***
#### RSO
**Attributes:**
* id
* create_by_user_id
* university_id
* rso_type_id
* description

**Operations**

***
#### Event
**Attributes:**
* id
* name
* university_id
* created_by_user_id
* rso_id
* event_category_id
* description
* time
* date
* location_id
* contact_phone
* contact_email_address
* event_privacy_type

**Operations**

* hasOne('event_catagory')
* hasOne('university')
* hasOne('rso')

***
#### Comment
**Attributes:**
* id
* created_by_user_id
* content
* created_at
* updated_at

**Operations**

***
#### Rating
**Attributes:**
* id
* created_by_user_id
* stars
* created_at
* updated_at

**Operations**

***
#### Membership
**Attributes:**
* id
* user_id
* rso_id->nullable()
* university_id->nullable()

**Operations**

***
#### Location
**Attributes:**
* id
* name
* latitude
* longitude
    
**Operations**

***
#### Pictures
**Attributes:**
* id
* created_by_user_id
* university_id
* name
* link

**Operations**

***


### Tables

***
### Config Files

#### Event Privacy Type
**Attributes:**
* id
* type
    * public
    * private
    * rso_event
    
**Operations**

***
#### RSO Types
**Attributes:**
* id
* description

**Operations**

***
#### Event Catagory
**Attributes:**
* id
* name

**Operations**

***
## Technical Requirements

* 5 relational tables
* 10 SQL queries
* Support multiple concurrent users

***

## Folder structure notes

### Test folder:
* Unit tests
    * `yarn test` to run the unit tests
    * Save `var vm = this`
    * Then test variables and fucntions using `vm.whatever`
* E2E (integration) tests

* Karam- Javascript testing framework
* Yarn- Different frontend for npm. Can install like npm does. `yarn` can be used instead of `npm install`
* Directives
    * Use link and controller
    * pass params to contact parent controller
* `index.js` contains all states for routing
* Define functions in controllers using es6 notation

```
vm.func = () => {

}
```

* Making a directive
    1. Create directive in directives folder
    * Define using `angular.module('app')`
    * Use `.directive('button', function($log))`
    * Return a config object
        * Can use a template or templateUrl, just like the routes
        * Use `restrict: 'A'` to bind the name inside the directive element to the directive tag name (camel case is converted to dashed case)
        * Link function runs on the first cycle of the digest loop. Passes scope and elem. Scope is everything you want scope access to and elem is the html elemtn the directive is attached to

* Stylus files (.styl files)
    * only index.styl is imported
    * if you import a directive, it looks for in the index.styl file and includes the includes on that file
