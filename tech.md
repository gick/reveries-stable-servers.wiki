# Technical choices for back-end implementation

There are obviously a lot of possibilities in the technical choices for almost any computer science project. The programming paradigm, programming languages, tools and libraries... Making good initials choices is quite crucial, because obviously no-one want to start from scratch after 6 month because of a limitation imposed in this initial choice.

In my opinion, whatever the management think, people who will have to do the job should ultimately have the last word on all technical choices. Given of course that they are able to defend their choice with convincing argument, especially be able to give good counter argument against a different choice.

There are, as far as I can tell four key points in the technical choices:


1. Technology should allow each identified function of the future project (of course)

1. Technology should have the adequate level of stability/security required by the project objectives: you probably don't want to use a fancy NoSQL framework for forensic data, on they other hand it can certainly be 
helpful for a blogging platform.

1. Technology should have a large number of users (to ease transition or new recruitment)

1. Technology should allow an easy scalability for the number of users AND for adding new 

## Constraints imposed by the project objectives
**ReVeRIES authoring tool** main objective is to allow non IT expert to design _mobile learning games_. A _mobile learning game_ being, in that context, represented by a JSON schema conform to a mobile learning game metamodel.

In order to favor reusability, learning games should be decomposable into different reusable components. We identified differents level of granularity for learning game components:

1. Static content : image, text, html, video...

2. Game element (uses static content): **Point of interest**, games activities (MCQ, free text questions)

3. Unit games: requires static content, game elements, and [[post-conditions|postconditions]] 

4. Mobile learning games  : requires unit games and [[post-conditions|postconditions]]

Users should be able to share their resources at any level of granularity
      

## Technological choices

* AngularJS on both clients
* NodeJS as back end with NPM
* MongoDB as database (Mongoose) indexed with full text search

