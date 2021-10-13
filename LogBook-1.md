# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

[GitHub Code 1](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Pages/Index.cshtml)

[GitHub Code 2](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Pages/CurrencyConverter.cshtml.cs)    

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Form%20Page%20Task%201.JPG)

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Form%20Page%20Task%201.2.jpg)

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Form%20Page%20Task%201.3.JPG)


## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

[Currency Converter Code 1](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Pages/CurrencyConverter.cshtml)

[Currency Converter Code 2](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Pages/CurrencyConverter.cshtml.cs)

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Curremcy%20Converter%201.JPG)

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Curremcy%20Converter%201.2.JPG)

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Curremcy%20Converter%201.3.JPG)

![](https://github.com/BNU-550/asp-razor-currencyconverter-Tyronne282/blob/master/Screenshots/Curremcy%20Converter%201.4.JPG)

## Question 3 (2 markS)

Explain the difference between client-side code and server-side code.

The difference between client-side code and server-aide code is where the client-side code you are able to see the code throough the browser which can be viewed thorugh the developer tools on the browser where as the server-side code the clients won't have access to them and the devloper can use languages such as C# and ASP.NET to make the website more dynamic and code for different devices. 

## Question 4 (2 marks)
What is the purpose of a database in a web application?

The purpose of a database is to store data and retrieve data for the specfic website, also it enables the website to perform quries ao the user can search for products through different filters for example Amazon uses a database so they can make one page which can be used for each products instead of making a page for each product. The user can also search for products through a searchbar or filters. 

## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

There is only one similarity between ASP.NET Web Forms and ASP.NET Core Razor pages is that they are both Frameworks designed for the Web but that is where the similarities end. ASP.NET Web Forms has been around for nearly two decades now, only works on windows and the way it works differs from ASP.NET Core Razor Pages, ASP.NET Web Forms works by sending the data from the client side to the server side then back to the client (Mcdonald, 2020). This can cause problems as the data can interrupted and timeout causing frustration for the user especially if the data has sensitive information like bank details.

However, with ASP.NET Core Razor, it is more lightweight framework and is designed to be modular unlike Web Forms which in turn the developers can pick and choose what they need for the job at hand. This also makes the code less bloated and makes it easier to maintain by other developers. Razor pages also sits on top of MVC framework meaning you do not have to know about MVC to use Razor Pages (Brind, 2019). Also, the big advantage that .Net Core has over Web forms been open source from the start, meaning that it can be used by developers that normally work outside Microsoft ecosystem for example .Net Core can be used by developers who work with Android or IOS (Ilyukha, 2021).

From a modern web development standpoint the ease of use, performance and flexibility has made .Net Core more popular with developers and the fact that the cloud has made it’s way into modern development has only propelled .Net Core as the more appropriate choice over Web Forms.  

References: 

* MacDonald, M. (2020) Did ASP.NET Web Forms Need to Die? Available at: https://medium.com/young-coder/did-asp-net-web-forms-need-to-die-4b7bce958aaa (Accessed: 13 October 2021)
* Brind, M. (2019) Razor Pages: the Natural Successor to Web Forms. Available at: https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms (Accessed: 13 October 2021)
* Ilyukha, V. (2021) What is the Difference between ASP.Net vs ASP.Net Core? Available at: https://jelvix.com/blog/asp-net-vs-asp-net-core (Accessed: 13 October 2021)