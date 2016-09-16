Take a sneak peak in **index.html**, **js/app.js** and **js/controller.js**

We start by specifying `data-ng-app=bloodBankApp` in `index.html` file. This directive tells the AngularJS parser to load the `bloodBankApp` module and attach it to our page. Where is this module defined by-the way? Questions later, continue reading please. :wink: 

Next is the `app.js` file. It creates the application module named `bloodBankApp`. We have a config and a run block attached to our module. 

As the name suggests, the config block provide the basic configuration required by our application. Don't worry if you are unaware of `$stateProvider` service. For now, just remember that it is an alternative, a better one, over `$routeProvider` service. Both these services handle routing in application. 

Our **config** block basically tells angular that if the URL contains **/banks** then load the template named `listEntries.html(present in views folder)` inside an element(in index.html) that has `ui-view` directive set on it 

The **run** block performs the one-off initialization task which is preparing the list of states to be shown in the drop-down. It uses `$http` service to make an ajax call, retrieves `IndianStates.json` from **data** folder and populates the result in drop-down field meant to select state.

**Controllers**
So when the main page(index.html) loads, it shows two drop-downs to user to select state and city and a button to perform the search. The state drop-down is populated with values that were fetched in `run` block of application module **bloodBankApp**. Notice, that the city drop-down and the `Locate banks` button are disabled.

It makes sense to select state first and then load the city drop-down with list of cities in the state selected. Also, once user selects a state the button should be enabled to locate blood banks at state level. So how do we achieve this dynamic behavior. Enter the controllers.

Controllers are where we define behavior by defining functions and values. Notice that in `index.html` we have 
```html
<div class="container" data-ng-controller="MainController">
```

The data-ng-controller directive instructs angular to attach a controller named `MainController` to our container div.
It is inside this controller where we define methods/functions to handle the user events, like selecting a state from the first drop-down or clicking of `locate Banks` button.

Notice the first select element in index.html. It looks like below
```html
<select id="stateDrpdwn" .... ng-model="state" data-ng-change="getCities()">
```

You might have figured out by now that selecting any value from state drop-down will trigger an 'onChange' event and `getCities` function handles what action should be taken for this event. Where is the `getCities` method defined? You guessed it correct, inside our `MainController` controller.

The `getCities` method inside MainController performs a task similar to what was done in `run` block of main module. It accesses the state selected by user through `$scope.state` and makes a JSON request via `$http` to fetch the state specific list of cities. Then we load the response in the DOM element that corresponds to city drop-down. Each time when we select a different state, the previous list of cities that were loaded should be cleared off. To handle this, we have `clearList()` method and we call it before making the ajax request to fetch state-specific city list.
