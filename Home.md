# FINANCIAL APPLICATION PROGRAM WITH PYTHON (fin_app)
This Python program simulates a mobile banking application, allowing users to create accounts with different banks, perform various transactions, and manage their accounts. It guides users through account creation, login, and transaction processes, ensuring input validation and providing a seamless user experience.

## Introduction:
The program starts with a message informing users about its purpose - simulating a mobile financial application for bank transactions.
## Bank Selection:
Users are presented with options to create an account with different banks: FirstBank, GtBank, or UBA.
The user is prompted to select a bank by entering the corresponding number.
## Account Creation:
After selecting a bank, the user is prompted to input personal information to create an account:
First name
Second name
Four-digit password (entered twice for confirmation)
Phone number (11 digits)
The program validates the password to ensure it matches the confirmation and the phone number to ensure it has 11 digits.
Upon successful account creation, the program confirms the details and provides the user's account name and number.
## Login:
The user is prompted to log in with their phone number and password.
The program validates the login credentials.
## Main Menu:
Upon successful login, the program displays a welcome message and the user's account balance.
The user is presented with options to perform transactions or exit the program.
## Transaction Handling:
If the user chooses to perform a transaction:
They are prompted to select an operation from a list of options:
Deposit
Transfer
Buy Airtime
Buy Data
Pay for Utility
Based on the selected operation, the program prompts the user for additional information (e.g., amount, source bank, password).
Transactions are processed according to the selected operation:
For example, for a deposit operation, the program increments the account balance by the specified amount.
The program handles other transaction operations similarly, validating inputs and updating the account balance accordingly.
## Looping:
After completing a transaction, the program prompts the user if they would like to perform another transaction.
The program continues looping until the user chooses to exit by entering "No" when prompted.