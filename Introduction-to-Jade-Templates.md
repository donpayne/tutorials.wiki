# What is a Template Engine?
First let's explain the MVC pattern.  MVC stands for Model (data), View (presentation), Controller (logic).  The idea is to create a separation of concerns.  A template engine focuses on abstracting the responsibility of presenting the view that the user will interact with.  It is very important to strictly separate the presentation from the logic!  

The template engine merely provides the developer a method to cleanly present data from the model so that the code used to manipulate the DOM does not get intermingled with model data or business logic.  This makes it much easier to maintain complex business logic and model data because the code is more focused. Another benefit is that templates are reusable.  Reusing code reduces redundancy and the errors associated with code that that is copied  or not maintained in all of its instances.

A few recommendations to get the most out of Jade
- Create a jade layout to handle all markup that every page will consume.
- Create jade files for each route that will inherit the layout markup.
- Create jade fragments that can be included as needed (i.e., headers, footers, etc)
- Create client-side jade fragments to render changes to the DOM
- Pass data to the template that is clean and ready to present
- NEVER EDIT THE DOM DIRECTLY, NO MATTER HOW SMALL THE CHANGE!!!