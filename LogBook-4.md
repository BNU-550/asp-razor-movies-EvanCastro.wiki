# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. Git is a Distributed Version Control System (DVCS) that saves several versions of a file (or set of files) such that any version can be retrieved at any time.

2. "push" sends a collection of commits and the objects they point to to a remote location. "Pull" is defined as copying a set of commits and referred objects from a remote location.Finally "commit" makes a current version of the project, pointing to modified directories, files, and so on, as well as one or more parent commits.

3. The clone command copies an existing repository to your local computer's working directory.

4. A branch is a repository version that differs from the main working project. A git project can have multiple branches.

5. A pull request is a Git event in which a contributor requests that the maintainer of a Git repository evaluate code that they want to merge into a project.

6.Issues are suggestions for improvements, tasks, or questions about the repository.


## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is defined as the process of removing all unnecessary characters from the entire code, that is, removing some unimportant characters from the general code without affecting the functionality or effectiveness of the general code. It enables simple access to the webpage by providing the user with access to the minified version of the webpage rather than sending them the complete version of the webpage. This allows visitors to effortlessly interact with a webpage while still having access to the entire website's information. It improves response speeds while decreasing loading time. Minification is also done to reduce the file size


## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a free and open source front end programming framework for building websites and online applications. Bootstrap is beneficial since it generates a responsive site design that can accommodate all screen sizes. Bootstrap allows up to 12 columns across the page. 

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

[INSERT ANSWER HERE]

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark means that the following can be assigned a nullable type. 

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)? Model
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages

MVC (Model-View-Controller) is an architectural design paradigm that promotes better application structure by separating responsibilities. It separates an interactive programme into three parts: Model, View, and Controller. Model is responsible for managing the data of the application, View on the other hand handles the presentation of the model in a specific format. Controller reacts to user input and interacts with the data model objects The controller receives the input, verifies it if necessary, and then delivers the input to the model. The business logic predominantly reside in Model. C# can be used in View because the scripts that employ the delimiters % and % > to indicate the beginning and end of a script are written in C#.

Razor Pages is frequently referred to as an implementation of the MVVM (Model, View, View Model) design. The MVVM paradigm is used in applications where the presentation and model are on the same layer. The fact that the view is automatically updated to reflect changes to the underlying model is a key characteristic of MVVM. This process is often governed by two-way binding and an implementation of the Observer design. In a server-side web application, the model is on the server and the view is on the client. In such a distributed architecture, you must design additional sophisticated layers to achieve anything resembling the Observer pattern.