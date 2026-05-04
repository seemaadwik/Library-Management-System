# Library-Management-System
A robust and lightweight Command Line Interface (CLI) application built with Python to streamline library operations. This project demonstrates the practical use of Object-Oriented Programming (OOP) and Data Persistence using CSV file handling.
Features
Book Management: Easily add new books with details like Title, Author, and ISBN.

Persistent Storage: All data is saved in library_data.csv, ensuring your information remains intact even after closing the program.

Automatic Data Loading: The system automatically checks for existing data files on startup and loads them into memory.

Real-time Inventory: View the entire library collection at a glance, including the current status (Available/Borrowed) of each book.

Borrowing Logic: Integrated logic to track book availability and prevent double-borrowing using unique ISBN identifiers.
Technical Stack
Language: Python 3.x

Data Format: CSV (Comma Separated Values)

Key Modules: csv (for data handling), os (for file path verification)
Project Structure
The project is structured into two primary classes to ensure clean, maintainable code:

book Class: Handles individual book attributes and provides a formatted string representation of the book's status.

library Class: Manages the collection of books, handles the logic for borrowing, and performs all I/O operations (Saving/Loading CSV).
Operations:

Input the initial book details as prompted.

Use the interactive loop to add multiple books.

The system will automatically attempt to borrow a test ISBN (e.g., "101") and then save the final state to the CSV file.
How to Use
Setup: Ensure you have Python installed on your machine.

Run the Script: Execute the notebook or script.
