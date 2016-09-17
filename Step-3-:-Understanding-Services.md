Notice the code inside `run` block of **app.js** and `getCities()` method of **controllers.js**. They are almost alike.
Both the methods make an ajax call to fetch JSON data and populate that data in a drop-down.

The `run` block fetches list of states and prepares **state** drop-down whereas `getCities()` method fetches list of cities and prepares **city** drop-down. Do you smell the need for a common code? A re-usable function(s) that can be called from as many places as we like.

Enter the **AngularJS Services**.

`Services` provide additional functionality to controller and it is a good practice to move view-independent logic from the controller into a service. Once a service is initialized, it can be used from various parts of an application.

