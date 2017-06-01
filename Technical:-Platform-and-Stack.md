# Technical: Platform and Stack
This page is intended to explain our decisions about the platform and stack used for InForm. For additional questions, please visit our Contact page. 

## Why Local Hosting?
We chose to deploy using a locally hosted server for a number of reasons:
* No outgoing network connections
* HIPAA compliant if server is properly secured
* Not bound by a cloud service ToS 
* No need to purchase cloud storage

## Why Docker?
Docker allows for easy deploy by creating 'containers' that hold all the dependencies of the tool. Our dependencies have hard-coded version numbers instead of fetching the latest versions in order to reduce the risk of a future update interfering with the function of the system. Docker also allows for the tool to be 'restarted' if something fails, including if the host server turns off, without the client needing to enter the command line and bring the tool back up manually. 

## Why Django?
Django is a Python-based back-end framework. It came with the following benefits:
* Python is a low barrier language. Any team member can pick it up quickly, and there are many tutorials.
* Django is marketed as a web framework for "perfectionists with deadlines". It is an all inclusive framework that handles every part of MVC (Model View Controller). This allowed us to limit our dependence on 3rd party libraries.
* Built in object relational mapper for SQL entities, including a cross platform SQL api. 
* Built in admin page for manually updating SQL entities, putting more control in our client's hands.
* Cross platform (did not force us into a front-end stack)

## Why React?
Our primary rationale for using React was that our team all had experience with it. Other web frameworks such as Angular and jQuery would have been equally usable, but switching from React in the future is not recommended as the entire front end was built with React in mind and would need to be rebuilt. 

## Why SQL?
Because this system is not intended to operate at scale, the performance benefits of NoSQL are outweighed by the other benefits of SQL. The system is intended to require minimum maintenance, so tightly restricting the types of inputs is critical to continued function without significant support. As an added benefit, our client's needs were very clear and we were able to articulate them in a SQL-based schema. 
