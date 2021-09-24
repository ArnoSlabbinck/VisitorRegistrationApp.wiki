Welcome to the VisitorRegistrationApp wiki!
This is a simple Visitor registration application


Description:
- Simple application to register visitors that enter a building. When entering the office building visitors must register themselves at the front desk. 
   Upon exiting the building, the visitors must sign out at the front desk. 


Requirements:  
- Sign-in
- Visitors must register with following data
    Name
    Email
    Company
    Visiting company (select from a list of companies)
    Appointment with (based on the selected company)
    Sign-out

- When leaving visitors must sign out, based on the email of the visitor and the visitors that are currently in the building. 
Administration panel

- In the administration panel the user should be able to
- Manage the list of companies
- Manage the employees of a company
- See a list of visitors currently in the building
- Text based search all registrations on
      Visitor name
      Visitor email
      Visiting company
      Appointment with
      Each registration must have a start and end date
      Technical requirements
- MsSql server based
- N-Tier setup
- Using .net Core 
- Using Entity framework Core
- Implement a repository pattern
- Implement Unit testing
- Front-end MVC Core



Goals
- Functional 
- Create a functional and technical analysis
- Using the out of the box provided CSS create a minimalistic, clean and easy to use GUI
- technical
- Create a 3-tier architecture (DAL, BI, GUI)
- Make use of interface and ‘base’ classes where necessary
- Implement the repository pattern
- Make use of DTO’s 
- Create ‘mappers’ where necessary
- Implement and configure dependency injection
- Use the standard MVC implementation
- Implement global exception handling
- Use the SOLID principles to create clean and readable code