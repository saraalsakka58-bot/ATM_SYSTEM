# 🏧 ATM Management System – C++

A comprehensive ATM Simulation System built with C++ that provides a realistic interface for bank clients to manage their accounts securely. The system uses file-based storage to maintain persistent client records.

## 🛠️ Core Features

* Secure Login: Access control via Account Number and Pin Code verification.
* Quick Withdraw: Pre-defined withdrawal options ($20, $50, $100, etc.) for faster transactions.
* Normal Withdraw: Custom withdrawal amounts with validation to ensure they are multiples of 5.
* Deposit System: Ability to add funds to the account with real-time balance updates.
* Balance Inquiry: Instant check of the current account balance.
* Data Persistence: Automatically saves all transactions and updates to the Clients.txt database.

## 💻 Technical Highlights

* Advanced File Handling: Reading, parsing, and updating structured data from text files using delimiters (#//#).
* Data Structures: Used struct for client records and vector for dynamic data management.
* Input Validation: Robust checks for insufficient funds and invalid inputs.

## 📂 Project Structure

* Source.cpp: Contains the main logic and ATM functional operations.
* Clients.txt: The database file used for storing client account details.
