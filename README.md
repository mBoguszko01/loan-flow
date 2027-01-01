# loan-flow

## Project Overview
Loan-flow is an app that supports the process of loans.  
App helps the bank worker to collect all the data needed to start the proccess for the client.
## Project Scope
### Version 0.1 Scope
The 0.1 version of the app is a **prototype**. The whole proccess runs in a console and the app does not have a database access (restarting the application results in the loss of all the data).

## Functional Requirements
- sending forms
  - validation of the input
- listing of all the send forms
- viewing form details
## Validation Rules
### Personal data
- first name
  - obligatory, 2-50 chars
- last name
  - obligatory, 2-50 chars
- PESEL
  - obligatory, 11 digits
  - birth of date should be valid eg. 993102***** should return validation error
- Email
  - obligatory,
- Phone number
  - obligatory, 9 digits
### Financial data
> All numerical data is given in PLN with double digit precision  
> Allowed formats of input:
> - 5000
> - 5000.00
> - 5000,00
> - 5000.5
> - 5000,5

- monthly income
  - greater than 0
- monthly expanse
  - greater than or equal to 0
- source of income
  - obligatory, list of values
    - umowa o prace
    - umowa zlecenie
    - umowa o dzieło
    - działalność gospodarcza
    - emerytura
    - renta

### Loan data
- loan amount
  - between 1000 and 200 000
- loan period
  - between 3 and 120 months
- purpose
  - obligatory, list of values
    - remont mieszkania
    - zakup samochodu
    - edukacja
    - konsolidacja zobowiązań
    - dowolny cel konsumpcyjny
    - inny

### Data automaticaly generated for each form
- status
  - registered (at version 0.1 the only possible option)
  - w trakcie analizy
  - accepted
  - rejected
  - canceled
- form number
  - format: LF-YEAR-NUMBER eg. LF-2027-021323
- date and time

## Business Rules
The application should check whether user with a given PESEL number has already registered any form. If so application has to check if the firstname and lastname are the same. Otherwise the validation error should be presented. 

## Technical Constraints
The version 0.1 is a prototype. It is only working locally. It does not implement any database.
## Out of Scope
- db
- logging
- roles