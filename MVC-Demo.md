This wiki will keep track of my progress as I gain familiarity with .NET framework and accompanying information. Upon first use the port for local hosting was :50174.

1.1 - When the webpage is first called the Index method is going to be called. 

1.2 - When clicking "Account" and "Contact" from the webpage, the site uses the [Public ActionResult About()] & [Public ActionResult Contact()] method. 

1.3 - A controller was then added to project. Code edited to append /helloWorld to the local host address and to display message of "This is my default action" from the called method. 

2.1 - Code then altered to pass parameter information direct from the URL to the [controller]. 

2.2 - Passed parameters as route data as opposed to query strings.

3.1 - When adding a view, using the shared view folder allows any added pages to have a uniform presentation to the end user without having to create a template for each. 

3.2 - The viewBag is a way to pass information from the controller to the view. 

//3.3


4.1 - The DBContext<movie> (DBSet?) represents the movie database context which handles fetching, storing, and updating Movie class instances in a database. 

4.2 - Get/Set allows a program to access information stored withing a collection and also allows for information to be altered within said collection. 

//5.1

5.2 - Connection strings are stored in the Webconfig folder. 

5.3 - Format for connection strings: Add name.connectionString.dataSourceLocation. 


8.1 "Search" functions as a get as opposed to a post as you do not want alterations to the data, only retrieve and view. 

8.2 - The controller filters the movie results using Linq.queries and the Index method. 

8.3 - The controller checks if the search string isNull or empty. If it is then it will return a view of all movies available. 

9.1 - The "Seed" method helps to create the initial values in the database. 

9.2 - It is important to ensure that only values that do not exist are added during migration and seeding so that no errors of redundancy will happen during the compiling of the program. 

9.3 - 



