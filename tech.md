# Technical choices for back-end implementation

There are obviously a lot of possibilities in the technical choices for almost any computer science project. The programming paradigm, programming languages, tools and libraries... Making good initials choices is quite crucial, because obviously no-one want to start from scratch after 6 month because of a limitation imposed in this initial choice.

There are, as far as I can tell four key points in the technical choices:

1. Technology should allow each identified function of the application (functional constraint). In our case, the application users are the serious games designers.   

1. Technology should allow future work on identified scientific problems. In our case, one important question is to construct a usable repository of mobile learning games elements. Semantic search through this repository is likely to be investigated. (design constraints)

1. Technology should allow an easy scalability regarding number of users of the application. This implies that future developments should not be impaired by technological choices. (dev process constraint)

## Functional constraints in ReVeRIES authoring tool
**ReVeRIES authoring tool** main objective is to allow non IT expert to design _mobile learning games_. A _mobile learning game_ being, in that context, represented by a JSON schema conform to a mobile learning game metamodel.

In order to favor reusability, learning games should be decomposable into different reusable components. We identified differents level of granularity for learning game components:

1. Static content : image, text, html, video...

2. Game element (uses static content): **Point of interest**, games activities (MCQ, free text questions)

3. Unit games: requires static content, game elements, and [[post-conditions|postconditions]] 

4. Mobile learning games  : requires unit games and [[post-conditions|postconditions]]

Users should be able to share their resources at any level of granularity. In the current version of ReVeRIES, a resource is either private or public. A private resource can be accessed and modified by the user that created it, while a public resource can be access by all users (the modification right is still only granted to the creator).

These functionalities gives us an high level view of the application:
* Creation of sharable resources imposes a central resource database. In practice, a client server application.
* Resources structures are complex and likely to change. This is a strong point favoring a document driven database for storing user resources (over a relational database).
* Future users are not IT experts. Although we can not make hypothesis about their computer working environment. To reduce the development cost while not limiting the app to a specific OS, a web based application seems reasonable.        
      
## Design constraints


## Technological choices

* AngularJS on both clients
* NodeJS as back end with NPM
* MongoDB as database (Mongoose) indexed with full text search

