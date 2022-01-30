Welcome to the bankAccountSG wiki!

This project is a solution for the bank account kata proposed by SG CIB

User Stories
·       US 1:
In order to save money
As a bank client
I want to make a deposit in my account

·       US 2:
In order to retrieve some or all of my savings
As a bank client
I want to make a withdrawal from my account

·       US 3:
In order to check my operations
As a bank client
I want to see the history (operation, date, amount, balance) of my operations

This project has been developped with the frameworks springboot, lombok, swagger and karate test.

To install lombok, please see this page https://projectlombok.org/setup/eclipse

I have done the UML diagram with https://app.diagrams.net/ to modelize the problem. The filename is at the root of the project bankaccount.drawio.

To inspect the database run the file BankAccountExposition.java and go to http://localhost:8080/h2 with url jdbc:h2:mem:testdb, user:sa, passsword:password

To see the documentation follow this link http://localhost:8080/swagger-ui.html

To run the tests, you need to run the file KarateTests.java and the features are in the folder test/AccountRS.feature

