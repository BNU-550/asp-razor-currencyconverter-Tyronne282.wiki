## Task 1 Razor Pages Movies (8 marks)

_Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:_

_ASP.NET Core 5.0 Razor Pages Movies Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>

_1. Successfully created a Razor Pages App_<br>
_2. Added a model_<br>
_3. Scaffolded the model_<br>
_4. Added your 3 favourite movies_<br>

_Screenshot your code and working UI where appropriate_

[Github Link](https://github.com/BNU-550/asp-mvc-movies-Tyronne282)

![](https://github.com/BNU-550/asp-mvc-movies-Tyronne282/blob/master/MVC-Razor-Movies/Screenshots/Model%20ScreenShot.png)
![](https://github.com/BNU-550/asp-mvc-movies-Tyronne282/blob/master/MVC-Razor-Movies/Screenshots/List%20of%20movies%20ScreenShot.png)

 
## Task 2 MVC Movies (8 marks)

_Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:_

_ASP.NET Core 5.0 MVC Movies Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>
_1. Created an MVC App_<br>
_2. Added and model_<br>
_3. Scaffolded a model_<br>
_4. Added your three favourite movies_<br>

_Screenshot your code and working UI where appropriate_

[Github Link](https://github.com/BNU-550/asp-razor-movies-Tyronne282/tree/master)
![](https://github.com/BNU-550/asp-razor-movies-Tyronne282/blob/master/ASP_Razor_Movies/Screenshots/Model%20ScreenShot.png)
![](https://github.com/BNU-550/asp-razor-movies-Tyronne282/blob/master/ASP_Razor_Movies/Screenshots/List%20of%20movies%20screenshot.png)

## Task 3 Razor Pages Contoso (10 marks)

_Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:_

_ASP.NET Core 5.0 Razor Pages Contoso Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>
_5. Successfully setup the ASP.NET core web app_<br>
_6. Configured a model_<br>
_7. Scaffolded the model_<br>
_8. Initialised a database and seeded the database_<br>

_Use test data where the first five student names are people you know._

_Screenshot your code and working UI where appropriate_

[Github Link](https://github.com/BNU-550/asp-razor-contoso-Tyronne282/tree/master)

![](https://github.com/BNU-550/asp-razor-contoso-Tyronne282/blob/master/ASP_RazorContoso/Screenshots/List%20of%20students.png)

## Task 4 MVC Contoso (10 marks)

_Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:_

_ASP.NET Core 5.0 MVC Contoso Tutorial_

_Provide suitable evidence in the form of screenshots that you have:_<br>
_5. Successfully setup the ASP.NET core web app_<br>
_6. Configured a model_<br>
_7. Scaffolded the model_<br>
_8. Initialised a database and seeded the database_<br>

_Use test data where the first five student names are people you know._

_Screenshot your code and working UI where appropriate_

[Github Link](https://github.com/BNU-550/asp-mvc-contoso-Tyronne282/tree/master)

![](https://github.com/BNU-550/asp-mvc-contoso-Tyronne282/blob/master/ASP-MVC-Contoso/Screenshots/List%20of%20studetns.png)

## Question 5 (1 mark)

_Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?_

[INSERT ANSWER HERE]

## Question 6 (6 marks)

_Research the following concepts and explain in your own words what they are and how they differ from each other:_<br>
_- Database First_<br>
_- Model First_<br>
_- Code First_<br>

_(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)_

Database-First: This is where the Entity Framework that has been built into visual studio can create automatically a data model that relates to the database using classes and properties. All of the information is stored in a .edmx file.<br>

Model First: This is where you create a model using Visual Studios graphical designer tool, like the Database First the model and its relationship will be stored in a .edxm file.  

Code First: This is where we can code our own classes and properties that will correspond to the tables and columns if we don't have a database. Alongside this, you can use Migrations to help automate the process of deployment of the database. If you have a database already the Entity Framework can create the classes and properties in code. 

## Question 7 (2 marks): 

_Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?_

We used Code First for the first task as we created the classes and properties in C# from scratch and then used the Entity Framework with scaffolding to auto-generate the database using our code. We did this because it will help us to keep our database and code in sync with the use of data migrations.