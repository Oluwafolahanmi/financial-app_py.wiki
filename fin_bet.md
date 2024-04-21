# FINANCIAL APPLICATION PROGRAM WITH PYTHON (fin_bet)
This Python program simulates a mobile banking application, allowing users to create accounts with different banks, perform various transactions, and manage their accounts. It guides users through account creation, login, and transaction processes, ensuring input validation and providing a seamless user experience. The Python code defines two classes, Bank and bet, which simulate different banking and betting functionalities, respectively.

## Bank class:
The Bank class in this Python program facilitates user registration, login, and various banking operations like depositing funds, checking balances, and transferring money between accounts. It manages user account information using a dictionary and ensures security through password authentication. Users interact with the system through a main menu, where they can choose their desired operation.

### Initialization (__init__ method): 
Sets the administrative password and Initializes a dictionary user_info to store user account information. It also Initializes the user_acct attribute (to 1) to keep track of the user's current account number.

### HomePage Method:
* Displays the main menu options for the user: Login, Register, or Deposit.
* Based on the user's choice, calls the corresponding method: login, register, or deposit.

### Register Method:
* Prompts the user to input their personal information for registration: first name, last name, and password.
* Validates the password by confirming it.
* Generates a random account number and adds the user's information to user_info.
* Displays a confirmation message with the user's account number.
* Calls the login method to allow the user to log in after successful registration.

### Login Method:
* Prompts the user to input their account number.
* Validates the account number and prompts for the password.
* Validates the password and logs in the user if successful.
* If login fails, allows the user to try again or register.

### Operation Method:
* Displays options for different banking operations: Check Balance, Transfer, or Logout.
* Based on the user's choice, calls the corresponding method: checkBal, transfer, or returns to the homepage.

### CheckBal Method:
 Displays the user's account balance.

### Transfer Method:
* Allows the user to transfer money to another account.
* Validates the recipient's account and the transfer amount.
* deposit Method:
* Allows the user to deposit money into their account.
* Validates the account number and password.

## The Bet class:
The bet class extends the functionality of the Bank class to include betting-related operations. It inherits attributes and methods from the Bank class and introduces additional attributes like stake and win for betting functionality. Users can register, login, deposit funds, and play betting games. The class provides methods for staking bets, executing the betting game logic, and processing game outcomes.

### Initialization (__init__ method):
Inherits attributes and methods from the Bank class, overrides the user_info attribute to define a new set of user information for the betting application and Initializes additional attributes such as stake and win for betting functionality.

### HomePage1 Method:
* Displays the main menu options for the betting application: Login or Register.
* Calls the corresponding method based on the user's choice: login or register1.

### Register1 Method: 
Similar to the register method in the Bank class, allows users to register for the betting application.

### Operation1 Method: 
Displays options for betting operations (Check Balance, Deposit, Play game, or Logout) and calls the corresponding method based on the user's choice.

### Stake1 Method:
* Allows the user to stake an amount for betting.
* Validates the stake amount against the user's account balance.
* Proceeds to the betting game if the stake amount is valid.

### Staked Method:
Executes the betting game logic, generates random colors for the computer's selection and allows the user to guess colors. It calculates winnings based on the number of correct guesses.

### Win1 Method:
* Processes the outcome of the betting game.
* Updates the user's account balance based on the winnings.
* Allows the user to try again or return to the main menu.

### Game Method: 
Provides instructions for the betting game and allows the user to proceed with the game or return to the main menu.