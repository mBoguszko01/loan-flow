# loan-flow

## Project Overview
LoanFlow is an application designed to support the loan application process.
It helps loan officers collect and validate the applicant's personal and financial information required to register a loan application.
## Project Scope
### Version 0.1 Scope
Version 0.1 is a console-based prototype. All data is stored in memory and is lost when the application is closed.

## Functional Requirements
- Registering new loan applications
  - Validating user input
- Listing all registered loan applications
- Viewing loan application details
## Validation Rules
### Personal data
- first name
  - required, 2-50 characters
- last name
  - required, 2-100 characters
- PESEL
  - required, 11 digits
  - date of birth must be valid e.g. 993102***** should result in a validation error
  - date of birth must indicate that the person is an adult
- Email
  - required,
  - exactly one '@'
  - no white spaces
  - at least one character before '@' sign
  - at least one '.' in the domain part
  - last part of the domain part must be at least 2 characters long
- Phone number
  - required, 9 digits
### Financial data
> All monetary amounts are expressed in PLN and may contain up to two decimal places.  
> Allowed formats of input:
> - 5000
> - 5000.00
> - 5000,00
> - 5000.5
> - 5000,5

- monthly net income
  - greater than 0
- monthly financial obligations
  - greater than or equal to 0
- source of income
  - required, predefined list of values
    - employment contract
    - contract of mandate
    - contract for specific work
    - self-employment
    -	retirement pension
    -	disability pension

### Loan data
- requested loan amount
  - between 1000 and 200 000
- loan term
  - between 3 and 120 months
- loan purpose
  - required, predefined list of values
    - home renovation
    -	car purchase
    - education
    -	debt consolidation
    -	general consumer purposes
    - other

### Automatically generated application data
- status
  - registered (at version 0.1 the only possible option)
  - under review
  - approved
  - rejected
  - cancelled
- loan application number
  - format: LF-YEAR-NUMBER e.g. LF-2027-021323
- date and time

## Business Rules
- The system must check whether a loan application with the provided PESEL number already exists.

If a matching PESEL number is found, the applicant's first and last names must match the previously registered personal data. The comparison must be case-insensitive.

If either name does not match, the system must prevent registration and display a validation error.  

- One client must be able to register multiple loan applications

- Registered loan applications can not be edited nor deleted

- System does not implement credit score algorithm

- Loan application number must be unique
 
## User Flow
### Available menu options
- Registering new loan applications
- Listing of all registered loan applications
- Viewing loan application details
- Exit the application

### Registering new loan application process
- Loan officer is inputing all the needed data for the loan application process.
- After each input the system is checking if all the validation rules are met.
- After submiting all the data application is presenting the summary with all the fields that were inputed.
  - If all the data is correct loan officer is submiting the loan application
  - If there is something wrong loan officer can comeback and change the wrong value

## Technical Constraints
The version 0.1 is a consol-app prototype. It is only working locally. It does not implement any database.  
It is writen in vanilla java. Data is stored in a in-memory storage.
## Out of Scope
- database
- authentication
- authorization
- role-base access control