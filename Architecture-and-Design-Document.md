# Architecture and Design Document
## Product Purpose
Our product is a web app that will allow users to store a budget, and attach an account to a particular budget. The budget then allows the user to put transactions into a specific budget which will adjust the identified account balance accordingly. We also will allow for users to set a goal for the specific budget (i.e. I want to increase the balance to $5000 for this account/budget) and the app will help the user see what they would need to do to achieve this goal. 
## Purpose of this Document
This document provides an overview of the architecture that will be used in designing and implementing our Budget Projection web app. It is broken down into 3 sections, the overall product design, the front end design (the actual design of the web app), and back end design (the design of the database).
## Overall Product Design
The app will have two distinct parts and teams working on them: front-end (user interface) and back-end (authentication, functions, and database). The front-end will be implemented utilizing Angular, a JavaScript based framework that also utilizes HTML and CSS. The authentication will be implemented using the authentication service provided by Firebase. The backend will implement a JavaScript RESTful API for various services, including accessing firebase firestore for the database.
## Front End Design
The front end will handle registering users, signing in and out, and deleting users through the Firebase Authentication flow. Angular components will be used to display data and organize the events being displayed to the end user, allowing them to interact with the data in a manner that meets the requirements described in a different document. The primary color of the app will be a darker blue (hex #3577f1), the secondary color will be a slightly lighter blue (hex #38eef1) and the accent color will be a green (hex #42dd8e). The main font used throughout the application will be Lato. We will focus on making the application as intuitive and simple as possible, minimizing the effort needed to navigate through the app.

![](https://github.com/gzapata90/budgetProjectionApp/blob/master/login-image.png)


### Application Flow
Above is a screenshot of our first view, the application login/register page. Here the users will be able to either register a new account (Firebase) or login to their account. Once logged in, our second view will have a dashboard of sorts showing a summary of the user’s account status and activity. On the bottom of this page there will be different tabs that the user can navigate to. In addition to the dashboard tab, there will be a tab for transaction history, budgets, projections, and account settings. 



## Back End Design
![](https://github.com/gzapata90/budgetProjectionApp/blob/master/backend-design.png)
The back end is being designed using a JavaScript API that is being developed by our team to access our database. We are developing our app to use Google Firebase’s Firestore database. In order to handle security we are also going to use the authentication features that exist for Google Firebase. 

### Firebase Firestore
We decided to use Firebase Firestore as our database for this project because it allows us to store our data easily in a way that is easily scalable and has a functional API already set up for us to access and save data we store. 








### Database Design
![](https://github.com/gzapata90/budgetProjectionApp/blob/master/database-design.png)
Budgets each have a unique budgetID, as well as a unique name. Upon creation, we fill in the creation date. The Description field gives us some information to help the user remember what the budget is about. The uidOfOwner is to allow us to know how it is connected to the user(s). Goal is a field that will hold the current goal amount that has been set for the budget. Goals are what we are trying to help you achieve with the projections. The projections are not stored in the database because they are calculated based on the goal amount and the transactions. 

Accounts are connected to budget and will hold a balance, which is the current amount in the account. The accountID is an identifier for the account, and the description tell us what the account is for.

Transactions will hold an amount which is the amount that the transaction will be adding or removing from the account. The date is when the transaction occurred, accountID is which account the transaction affects. Description is what the transaction is for. Type will tell us if it is a expense or a credit. Transactions are stored in the budget object in order to allow users to change which account a transaction affects more easily.

### Firebase Authentication
We are using firebase authentication as the authentication platform for our webapp. Firebase  authentication handles the authentication for us. We currently have it set up to only allow users to authenticate based on email and password. Firebase stores who is registered, and the actual registration flows were described in the front-end.

### JavaScript RESTful API
We plan on creating an API using a node.js server running express. We need an API so that the front end has no direct access to the back end, to allow us to provide other services aside from just data access, and so that we can control what kind of calls are made to our database.

The node.js server will define a series of routes that can be accessed by clients with proper authentication to access the services provided.

The server will run on a machine separate from Firebase (where is to be determined).

The different routes are as follows, and each expects an Authorization header containing the firebase token obtained through authentication on the front-end:

POST serverURL/createUser

This will be the API call to handle creating a user for our app. Assuming a valid token was presented, this method will create the initial budget and account for the user and return that information to the front-end.

POST serverURL/budgetID/transaction

This API call will handle the creation of a transaction for a specific budget. This function takes in the post body a transaction object that is defined by the database and adds it to the database.

PUT serverURL/budgetID/goal

This API call handles the changing and setting of a goal. The goal is passed in through the request body and should be a number. BudgetID tells us what budget the goal needs to be applied to.

GET serverURL/budgetID

This API call handles retrieving the budgets information from the database. We will pass in the budget ID and will return the information specific to that budget.

GET serverURL/budgetID/transactions

This API call will handle retrieving all of the transactions for a single budget. It will take in a budgetID and will return all of the transactions for a single budget.

GET serverURL/budgetID/transactionID

This API call will handle retrieving a single transactions info for a budget. It will take in a transaction ID and will return the information for that transaction

DELETE serverURL/budgetID/transactionID

This API call will handle removing transactions that has a date in the future, This function takes in the transaction and budget IDs and removes that transaction from that specific budget.

DELETE serverURL/budgetID

This API call will handle removing a budget from the web app and should be called before a user is deleted on the front-end. It will also make sure to remove any account and transaction that is associated with it. This function will take in the budgetID of the budget that you would like to delete and then removes it and all of its subcollections from the database.




Any possible updates to the document can be found [here](https://docs.google.com/document/d/1aKAK2usig-DSk2PJtDqkI7507YwflbxlaPq_BjjRDSM/edit#) .
