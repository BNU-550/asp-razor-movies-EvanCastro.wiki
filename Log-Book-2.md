Welcome to the asp-mvc-movies-EvanCastro wiki!
# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-movies-EvanCastro/tree/master/asp-razor-movies

![image](https://user-images.githubusercontent.com/77395678/139180447-5d17c3fe-7c85-4bdf-b818-1c74fa5173fa.png)

![image](https://user-images.githubusercontent.com/77395678/139180586-a93f232b-b3f1-4ad7-a53c-3527a427dc07.png)
![](https://github.com/BNU-550/asp-razor-movies-EvanCastro/blob/master/Scaffolding%20and%20models.PNG)



 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/XsXjq5mZ)

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-movies-EvanCastro-/tree/master/ASP-MVC-Movies
![](https://github.com/BNU-550/asp-mvc-movies-EvanCastro-/blob/master/Screenshots/List%20of%20Movies.png)
![](https://github.com/BNU-550/asp-mvc-movies-EvanCastro-/blob/master/Screenshots/MVC%20Models.png)
![](https://github.com/BNU-550/asp-mvc-movies-EvanCastro-/blob/master/Screenshots/required.png)

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-razor-contoso-EvanCastro/tree/master
![](https://github.com/BNU-550/asp-razor-contoso-EvanCastro/blob/master/Screenshot/Validation.png?raw=true)
![](https://github.com/BNU-550/asp-razor-contoso-EvanCastro/blob/master/Screenshot/Added%20Student.png?raw=true)
![](https://github.com/BNU-550/asp-razor-contoso-EvanCastro/blob/master/Screenshot/Drop%20data%20base%20pt1.png?raw=true)
![](https://github.com/BNU-550/asp-razor-contoso-EvanCastro/blob/master/Screenshot/Student%20Details%20.png?raw=true)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-contoso-EvanCastro/tree/master/ASP-MVC-Contoso
![](https://github.com/BNU-550/asp-mvc-contoso-EvanCastro/blob/master/Screenshots/Scaffolding%20and%20controller.png?raw=true)
![](https://github.com/BNU-550/asp-mvc-contoso-EvanCastro/blob/master/Screenshots/Web%20page.png?raw=true)

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The key advantage of EF over direct data access is increased developer productivity. We no longer write Assembly code; instead, we let the compiler produce it. As tools like EF improve, we will stop writing SQL and instead use them.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First-When a database is ready, the database first technique is employed; after that, Entity Framework will finish its job and construct plain old C# object entities.

- Model First- Model first approach is constructing a model first and allowing workflow to generate the database script and text template will generate the plain old C# objects entities. Model first Approach is limited on controlling both entities and database.

- Code First- Code First is a common strategy that gives you complete control over your code rather than the database.
We can execute all database operations from the code with this method, and manual updates to the database are no longer possible because everything is dependent on the code.

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)


## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

Razor pages is an example of database first approach and we used this type of approach in task 1 