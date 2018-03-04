# Test Plan and Specification

## Objective
The purpose of this document is to outline how we intend to verify that our application works correctly and in accordance with the requirements. The requirements document can be found here: https://github.com/gzapata90/budgetProjectionApp/wiki/Requirements-Document and specifies the requirements that will be referred to in this document, particularly the "MVP Feature Descriptions" section, which contains the numbers that will be referenced in the "Test Specification" section of this document. The major decision making process behind the things contained in this document focused on recognizing the limited time we have and the fact that we only have 1 of our people dedicated to Quality Assurance due to the nature of our product.

## Scope
The scope of our product to be tested involves the frontend and backend code that we write. We are not intending to test any of the library code that we utilize, with the assumption that it works as described. If we do come across code in a library that doesn't work, we will file an issue with that project and fix it if we have time. Our testing will be focused on the requirements specified in our requirements document, and ensuring that users are able to complete the flows that we create based on that.

## Testing Strategy - Overview
Our testing strategy will focus on allowing our team to focus on developing the MVP in the time frame allocated. Due to the nature of our product, the pieces of our application build upon one another. As such, the pieces we build first will likely change as we expand and build upon them. Thus, our testing strategy will be rather light on the automated tests to begin with, due in large part to the constant implementation changes that are anticipated to occur. In particular, we are avoiding mandating the utilization of Unit Tests. This might seem like a controversial choice, but by definition unit tests are testing that the app does what is specified-and therefore are tightly coupled to the implementation and need to be changed if there are any small changes or updates. Instead of unit tests, we will combine practical quality assurance tactics with manual testing and some end to end tests. Our main quality assurance tactic is code reviews, which involve another developer on that team (frontend or backend) and the quality assurance person running the code and reviewing each line to verify it works as specified. We will also utilize a Trello board as our main source of tasks and issues to be worked on, as an avenue for us to know what is currently being done and focus on that. If issues do come up in implementing something that are not related to the current requirement being worked on, a trello card is created to capture that work to be done in the future.

## Testing Strategy - Functionality
Our main functional testing strategy will focus on rational manual testing, and utilizing automated end to end tests as flows are completed with Protractor, a framework created by the Angular team for that purpose. We will have automated tests that cover our main user flows to ensure that they are working as specified, and the tests will be created as those flows are finished and then run at a minimum before every pull request is merged. This will allow us to have some amount of certainty in regards to possible regressions, without spending too much of our precious little time maintaining tests for things that are constantly changing. The development teams are free to write other types of tests as they feel they are needed, particularly with complex algorithms or code blocks that we need to be sure work. As of this stage of our application, we are planning to have some integration type tests for a couple API endpoints, such as the goal and projection related ones as those will be more complex than simple CRUD (create, read, update, delete) operations. Throughout our development process, we will manually test that changes haven't broken what we already have working and that new pieces work as intended. These manual tests will not be recorded anywhere, but will simply involve running the application and trying out the few pieces that have been built or touched at the time. As stated previously, once flows are nearing completion the Quality Assurance member will add automated tests for those in order to avoid having to manually test them as we build other user flows. Once we have a working application that fulfills the majority of the MVP requirements specified, we will have at least 1 user outside of our group test the application to ensure things work as specified as our form of user acceptance testing. This is anticipated to be done around the end of March, as it will allow for us to have a mostly working application. Once our base MVP is finished, we anticipate doing more User Acceptance Tests as we search for bugs in that product and figure out what we could improve on if the project were to continue. This would be around the first week in April, to allow us some time to make any required changes to meet our specifications.    

## Testing Strategy - Reliability
Our application is designed to be reliable, as long as it is functionally working, due to the environments we have chosen to deploy it in. For the backend services, we are utilizing Heroku as the deployment platform for the API. This allows us to automatically and quickly scale up our API servers as needed, and keep them reliably running. These servers connect to a database running on the Firebase servers, which we don't control. While the Firebase Cloud Firestore database is in beta still, we believe that it will be sufficiently reliable for our MVP. On the frontend, we are hosting our site through Firebase Hosting, which again allows us to not worry about the reliability of the server running the site but on our code itself. Due to all this, in order to have any assurance that our code is reliable we will run the automated end to end tests that we have at least once a day to ensure the application is running as much as is working. Towards the end of the semester this will imply running all automated tests that cover every user flow at least once a day, giving us a reasonable assurance that the site is performing as expected.

## Testing Strategy - Performance
We will utilize our best judgement in determining how "fast" our application needs to be. Since we are not directly controlling most of the platforms our application is running on we will have little capability to impact performance outside of making optimizations in our own code to minimize load times. Due to the nature of client-server communication, there is always some amount of latency that we cannot overcome simply by writing fast code. But, there are some things we intend to do in order to improve the performance of our application. The main steps we will take to improve performance for the frontend code are:
* Code Bundling - serving fewer files, thus requiring less round trip times to the file host
* Code Minification - serving smaller files, as whitespace is removed
* Tree Shaking - removing unused code, allowing us to serve even smaller files
* Uglification - serve even smaller files by doing things such as reducing variable names to as few letters as possible (as each letter is another byte, typically)

Because these steps are provided by Angular in their CLI, we will not test them. Therefore, our main performance testing strategy will be to utilize the Profiler in the developer tools and try to ensure there are no major performance issues. We will also utilize the developer tools Lighthouse Performance audit, in order to give us information on places to possibly improve our performance. To clarify, performance is not a major priority in our application due to its simplicity, but we will make sure that a reasonable level of performance is agreed upon by the team and met by the end of the MVP development phase.

## Environment Requirements
Our main environment for our target users and therefore our developers is the Google Chrome browser, and we are specifically targeting the 2 latest versions of that browser. We recognize that cross browser incompatibilities exist, but due to the MVP status of our product we are not concerned with a broad audience using it at this time.

## Test Schedule
As displayed in the graphic below, the majority of our testing will be manual, until about halfway through March when we anticipate having a couple of the user flows working and able to set up automated testing for them. At that point, we will focus on keeping those automated tests passing, as if they start failing it would indicate we broke something that was previously working.

![](https://github.com/gzapata90/budgetProjectionApp/blob/master/test-schedule.png)

Also indicated are the major milestones, namely the first user acceptance test towards the end of March and the anticipated completion of the first version of the MVP. Once that is completed, we should have automated tests for all the required flows that spawn from our requirements document, and be able to confidently user test the product for further improvements. 

## Test Specification
In this section, we will list all the main requirements from the requirements document and how the tests outlined previously will verify that requirement is met. The typical format will be:

1. Major Requirement (From Requirements document, for more details on it view that document)
    1. Verification Point/User Story (Manual)
    2. Verification Point/User Story (Automated Flow #X)
    3. Verification Point…

All tests described as part of Automated Flows will be run manually until there is enough working pieces to justify beginning to create the automated tests.

1. User Registration/Login
    1. A new visitor is able to register (Manual)
    1. A previous visitor is able to login (Automated Flow #2+)
    2. A visitor must be logged in to view anything in the application aside form the login/register screens (Automated Flow #1)

2. Budgets
    1. Upon registration, a visitor is presented with a screen that shows they have 1 budget that has 1 account and no transactions (Manual)
    2. Upon logging in, a visitor is presented with a screen showing the same information they last saw when visiting the site
        1. If a visitor had created no transactions, they would be shown the same screen as in 2.1 (Automated Flow #2)
        2. If a visitor had created at least 1 transaction, that transaction is still there upon a return visit (Automated Flow #3)
    3. Simple Transactions (not recurring yet) are able to be added to the default Budget
        1. Adding a transaction for the current day correctly adds it and displays it to the user (Automated Flow #3)
        2. Adding a transaction in the past correctly adds it and displays it to the user (Automated Flow #4)
        3. Adding a future-dated transaction correctly adds it and distinctly displays it to the user (Automated Flow #5)
        4. Future-dated transactions are able to be deleted (Automated Flow #5)
3. Recurrent Transactions
    1. Recurrent transactions are able to be created (Manual)
    2. Recurrent transactions are able to be created, starting in the future (Automated Flow #6)
    3. Recurrent transactions can be edited
        1. A single instance can be edited and removed from the recurrence (Manual)
        2. A new series can be created by editing one and all following it (Manual)
        3. The entire series can be edited (Automated Flow #6)
        4. It is possible to end a recurrence by deleting all future occurrences (Automated Flow #6)
4. Simple Budget Projections
    1. A logged in user is able to view their account balance on a given date (Manual)
    2. A logged in user is able to view their account balance for a given period (Manual)
    3. If a user has no recurring transactions, the projection is the same as the current balance (Automated Flow #3)
    4. If a user has no transactions at all, the projection is the default account balance - $0 (Automated Flow #2)
5. Simple Goals
    1. If a user has no recurrent transactions, attempting to input a goal gives them an error informing them that they need recurrent transactions to use this feature (Automated Flow #2)
    2. A user that does have recurrent transactions, is able to input a goal amount for their account (Manual)
        1. Users are able to verify that the given goal date is correct based on the recurrent transactions that have been entered (Manual)

Any additions to the document can be found [here](https://docs.google.com/document/d/1YNjOs2Rl9UfHT-XTrS5djY8nKSw_x1d3nbdygZSYPuk/edit#).
