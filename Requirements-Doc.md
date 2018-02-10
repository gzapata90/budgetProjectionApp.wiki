# Budget Projection App Requirements Document

## Table of Contents
1. [Product Purpose](#product-purpose)
1. [Minimum Viable Product](#minimum-viable-product)
1. [MVP Feature Descriptions](#mvp-feature-descriptions)
1. [Additional MVP Feature Enhancements](#additional-mvp-feature-enhancements)
1. [Things the App Will NOT Do](#things-the-app-will-not-do)

### Product Purpose

The Budget Projection App will be a web application that allows users to register and set up a budget with transactions and accounts, show projections over time, and setup financial goals and see how to meet them.

### Minimum Viable Product

The minimum viable product (MVP) description below outlines the feature set required in order to meet the purpose of the app as simply as possible. Because the application would not meet its purpose when missing any of the features listed below, they are all relatively equal priority. The order in which they are described is an attempt to detail the order they will have to be built in order to have a working product at each step of the way.

1. User Registration/Login
1. Budgets/Transactions
1. Recurrent Transactions
1. Simple Projections
1. Simple Goals

[Back to Top](#table-of-contents)

### MVP Feature Descriptions

1. User Registration/Login
    1. Users register/login utilizing an email and password combination
    1. Users must register/login to utilize any portion of the application, as it is all user specific
1. Budgets
    1. MVP Starts off with 1 budget per user, each containing 1 account
    1. Transactions are added to Budgets, not accounts, allowing for easier re-assignment
        1. Transactions have the following properties:
            1. Name
            1. Description
            1. Account (linked to)
            1. Amount
            1. Date
            1. One-time or recurrent
            1. Type: Income or expense
    1. Budgets can be viewed as an agenda (tabular) of transactions
1. Recurrent Transactions - Because these are so much more complicated, but necessary for the other features to work, they get their own section
    1. When transactions are selected to be recurring, the user is able to select frequency/dates and the end date
    1. When created, recurrent transactions are grouped into a series of transactions that can be edited at the same time
        1. When editing a series, the user can select to edit transactions similar to google Calendar events:
            1. A single instance (thus switching it a one-time transaction)
            1. The selected instance and following ones (thus making a new series with the original end date and updating the end date for the old one to be the selected instance) 
            1. All transactions in the series. 
1. Simple Budget Projections
    1. The application would have the capability to project what your budget would look like on a given date, given the recurring transactions that the user has input and the current balance
    1. These projections are input utilizing a date picker on the calendar views that allows the user to view their projected budget for the selected period
    1. There is also a "jump to date" capability on the agenda view that allows the user to see the balance of the account on the given date
1. Simple Goals
    1. User can input a goal amount that they would like their account to reach, and the application would predict when the account/budget would reach that point based on recurrent transactions (or tell the user that they need to input recurrent transactions for this feature to work)

[Back to Top](#table-of-contents)

### Additional MVP Feature Enhancements

These enhancements are not prioritized as of yet, in order to account for our lack of knowledge of what we will be capable of accomplishing beyond the MVP this early in the semester.

1. User Registration/Login
    1. Password reset mechanism
    1. Authentication/Registration through Google
1. Budgets/Transactions
    1. Users are capable of creating multiple budgets
    1. Budgets have multiple front-end views for the same data - Calendar periods (day, week, month, etc) in addition to the MVP agenda view
    1. Budgets are capable of containing more than 1 account
        1. Budgets support transfer type transactions to "move" transactions from one account to another
    1. User-definable categories are utilized to group transactions and allow for various goals described later
    1. Entire budgets can be cloned and edited (to allow for different projections without tainting data)
    1. Budgets can be shared with other users
        1. Budgets would include the list of users and their access level (view, edit, clone, share/delete)
    1. Budgets are able to be deleted
1. Recurrent Transactions
    1. Assignable to only 1 category
    1. Capability to clone/duplicate with different dates
1. Projections
    1. Updated to support the multiple accounts/categories described earlier
    1. Users can mark accounts/transactions to not be displayed in projections
1. Goals
    1. Users create a goal amount for every category in a budget (instead of just 1 for the entire budget, can either be a spending or savings goal depending on category) and the application will project when that goal would be reached given the past transaction history
    1. When a user defines a goal on a category that has no history (or very little?) the application asks for user input as to when the desired goal date is
1. Reports and Graphs
    1. Budgets/Accounts/Categories are able to generate reports 
        1. Group transactions and show totals (per category) and balance of selected type for a given period
    1. Possible graphs:
        1. Pie
        1. Histograms
        1. Others as requested?
    1. Exportable to PDF
1. Enhance On-boarding of users by creating pre-generated categories/accounts that are typically created by other users

[Back to Top](#table-of-contents)

### Things the App Will NOT Do

1. Handle 401K or other types of investments/accounts
1. Calculate Interest or Inflation or other time value of money sorts of things, or take them into account with projections
1. Pull data directly from bank accounts
    1. In order to simplify the application, and to increase the users' control we will keep our system independent from their actual money holdings
1. Hold any actual currency (aka we aren't a bank and never will be)

[Back to Top](#table-of-contents)