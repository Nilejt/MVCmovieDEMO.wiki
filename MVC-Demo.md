This wiki will keep track of my progress as I gain familiarity with .NET framework and accompanying information. Upon first use the port used for local hosting was :50174.

When the webpage is first called the Index method is going to be called. 


When clicking "Account" and "Contact" from the webpage, the site uses the [Public ActionResult About()] & [Public ActionResult Contact()] method. 

A controller was then added to project. Code edited to append /helloWorld to the local host address and to display message of "This is my default action" from the called method. 

Code then altered to pass parameter information direct from the URL to the [controller]. 

Passed parameters as route data as opposed to than them as query strings.