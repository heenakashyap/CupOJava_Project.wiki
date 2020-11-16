For iteration one of our project we distributed the points for each person (ten in total) as followed for the features we implemented:

**Feature: Login**
**Team Member: Adam McCallum**
**Points: 4**

**Feature: Registration**
**Team Member: Heena Kashyap**
**Points: 6**

**## Use Case #1**
Use case: Login
Primary actor: Transit User
Actor goal: The goal of the actor is to log into their account.
Preconditions: Transit User has registered

Scenario:

Transit User accesses the login page.
Transit User enters username and password.
Transit User clicks the login button.
Extensions:
2a. An incorrect username or password was entered.
2a1.The system displays a message indicating a wrong username or password so that the user can retry logging in.

Frequency of user: Daily
Channel to actor: Login page

**## Use Case #2**
Use case: Registration
Primary actor: Transit User
Actor goal: Create a new account with valid information.
Preconditions: None

Scenario:

Transit User accesses the register page.
Transit User enters all account information.
Transit User clicks register.
Extensions:
2a. The username or email was already taken.
2a1. The system prompts the Transit User to enter in a new username or email.
2b. The email entered is not a valid email.
2b1. The system prompts the Transit User to enter a valid email.
2c. The format for the phone number was incorrect.
2c1. The system prompts the Transit User to enter a valid phone number format.

Frequency of user: Daily
Channel to actor: Registration page