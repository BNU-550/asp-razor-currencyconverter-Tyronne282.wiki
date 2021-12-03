# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

1. Git is a distributed control system or VCS and is a really good tool for tracking changes in your code, collaborating and sharing with people. Git can track the changes made to a project so if you need to revert back to an older version because of mistakes you are able to do that, when working in groups Git is able to merge any changes into one final source. 

2. **Commit:** This puts any changes you made to the code to the repository on the local machine. 
   **Push:** Pushing is where you send the changes you made to the code to a remote repository in this case Github.
   **Pull:** Pull is the opposite to Push where you are able to get any changes to the code from the repository.

3. Cloning is where you take a copy of a remote repository and save it on a local machine

4. Branching is where you are able to isolate the code and work on any new features without affecting the rest of the project, if it works and everything is in order you can merge the branches to make one final project.

5. A pull request is where you notify the others in the team about the changes you have made and can request any feedback from the team, and like with branching when a pull request is ready to go you can merge the pull request with the main branch to make one project.

6. Issues is where you are able to keep track of any known bugs, improvements or general feedback in order to keep everything organised and easy to read. 

Reference: https://github.com/BNU-550/git-fundamentals-Tyronne282 [Accesed: 20 November 2021]    

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful.

Minification is where you make the code as small as possible while maintaining the same functionality. This is useful because this leads the code to be a more efficient program and the code is easier to read when other people work on the same code. 

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a framework that provides developers with a set of tools to help improve the UI for the program and the functionality of the front end applications such as making buttons, changing the colour of buttons and making tables dark or striped. Bootstrap grid systems are based on 12 columns which in turn makes it flexible for a range of screens.  

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Building your own signup and login system from scratch in ASP.net in visual studio would be a disadvantage as you are able to get it all done automatically through the Entity Framework which is provided by Microsoft. 

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

int? means that it will display the parameter data type which is a nullable data type, meaning that the value for the id can be null

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 

b) Where should your business logic predominantly reside (Models, Views, or Controllers)?

c) Can you use C# code in your Views? (yes/no – and then explain)

d) Explain the MVVM design pattern used by Razor Pages

a) **Models:** This forms the classes storing any application data usually in the database and it deals with any C# business logic at the same time.

**Views:** They are responsible for displaying the application UI while using HTML.

**Controllers:** They form the classes that handle any requests that come from the web browser. 

b) Business logic should reside in models 

c) You are able to use C# in Views, however, you will need to put the views at the top of the page with an @ and then that section should be highlighted.

d) MVVM stands for Model-View-ViewModel. This is similar to MVC as the Models and Views do the same job however the MVVM replaces the controller with a ViewModel to give better functionality and organisation for the front end UI 