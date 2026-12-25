# FestHub

A command-line application for managing concert events, artists, booking categories and promotional media, built in Java with SQLite. Developed as a group project for a software architecture class.

## Features
 
- Create, read, update and delete concert events, artists, booking categories and promo media
- Link artists and booking categories to events (many-to-many)
- Input validation for UUIDs, email addresses, image URLs, prices and ticket counts
- Data persists between sessions in a local SQLite database

## Built With
 
- Java 21
- Maven
- SQLite (via the `sqlite-jdbc` driver)
 
## Getting Started
 
You need JDK 21 or later and Maven.
 
```bash
git clone https://github.com/gabriela-hdz55/FestHub.git
cd FestHub
mvn compile exec:java
```
 
The database is created automatically at `data/festhub.db`.
 
## Usage
 
Enter commands as `[type] [action]`. For example, `1 1` creates a concert event.
 
| Type | Record           |
|------|------------------|
| 1    | Concert event    |
| 2    | Artist           |
| 3    | Booking category |
| 4    | Promo media      |
 
| Action | Meaning |
|--------|---------|
| 1      | Create  |
| 2      | Read    |
| 3      | Update  |
| 4      | Delete  |
 
Extra commands: `2 5` links or unlinks an artist and an event. `1 6` or `3 5` links or unlinks a category and an event.
 
Type `help` to see the menu or `exit` to quit.

## Background and Takeaways

The goal of this project was to build an application in a monolithic architecture based on given functional requirements. To make it as monolithic as possible, we put all functionality in one class and stored everything in one database. Using this architecture made development straightforward since the functions were all very simple. In addition, it was easy for us to deploy and run our CLI because all of the source code was in one place.

For the size of the project, a monolithic architecture was appropriate, but if it were larger we would run into issues. Our code was highly coupled, so any changes to shared functions would impact the entire application. If there were any errors, the entire CLI would crash and be unusable.

## Team
 
- Gabriela Hernandez
- Chloe de Lamare
- Henok Tsegai
- Richard Massalley
