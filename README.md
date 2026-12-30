# Inventory Management System

A JavaFX desktop application for managing stock, purchases, rentals and sales. I built it for an RDBMS course to explore how a relational database supports multiple users with different access levels.

## Run locally

Use a JDK 8 distribution that includes JavaFX, MySQL 8 and an isolated local database instance. The project includes its supporting JARs in [lib](lib/).

1. Clone the project with `git clone https://github.com/manishpxl/Inventory-System.git` and open the `Inventory-System` directory in IntelliJ IDEA.
2. Review [the SQL script](sql/inventory.sql) before importing it. **It selects the database named `inventory` and drops existing tables.** Only run it on a disposable instance where you can safely replace that data.
3. Open the script in MySQL Workbench on that instance and run it. Confirm that the `inventory` schema contains the application tables.
4. Check [DBConnection.java](src/main/java/others/DBConnection.java). It expects MySQL on `localhost:3306` and uses hardcoded connection details. Use a dedicated local development account and keep any credential changes out of Git.
5. Set `src` as the source root, add the JARs in `lib` as project dependencies and run [main.Main](src/main/Main.java). The login screen loads from [login.fxml](src/main/resources/view/login.fxml).

If you change the connection settings in the source, run the rebuilt application. The precompiled JAR in `jar/` does not pick up source edits.

## Diagrams and screens

UML Class Diagram:

![UML](images/diagrams/simplified-uml.png)

Database Schema:

![EER Diagram](images/diagrams/schema.png)

Prototypes:

![Dashboard](images/prototypes/Dashboard.png)

![Customers](images/prototypes/Customers.png)
