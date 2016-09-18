## Why create services?

Notice the code inside `run` block of **app.js** and `getCities()` method of **controllers.js**. They are almost alike.
Both the methods make an ajax call to fetch JSON data and populate that data in a drop-down.

The `run` block fetches list of states and prepares **state** drop-down whereas `getCities()` method fetches list of cities and prepares **city** drop-down. Do you smell the need for a common code? A re-usable function(s) that can be called from as many places as we like.

Enter the **AngularJS Services**.

`Services` provide additional functionality to controller and it is a good practice to move view-independent logic from the controller into a service. Once a service is initialized, it can be used from various parts of an application.

It's time to move to next level now. Move to Depth-3 by running below command:

`git checkout depth3`

Notice that we have a new file named `services.js` inside our **js** folder but this file is not included in our **index.html**. Include `services.js` using below code:

```html
<!-- paste this line in index.html-->
<script type="text/javascript" src="js/services.js"></script>
```

Open `services.js` file and examine the code. We are creating a new module, **appServices**, to store all the services that our application would require. We start with
defining services in our **appServices** module using the `service` method of `Module API`. Our first service, and we need only one for now, is called **JSONService**. In this service, we define two methods:

+ **getJSONFile** : takes the file name as a parameter and makes an AJAX call to fetch the file matching that name.

+ **populateData** : takes three parameters. The JSON data to be populated, the node/element in which data has to be filled
and the key in JSON data to be looked.

Now that our services module, **appServices** is defined, we need to inject this module in our application module **bloodBankApp**. Notice the first line in **app.js**. You will find that our services module is injected as below:

```javascript
angular.module('bloodBankApp',['appControllers','appServices', 'ui.router'])
```

Once the services module is injected into main application module, we can inject the individual services wherever it is required. You will find that the `run` block in **app.js** and `MainController` in **controllers.js** are injected with a service named **JSONService**.
