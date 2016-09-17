Move to Depth-2 by running below command:

`git checkout depth2`

**Controllers**

When the main page(index.html) loads, it shows two drop-downs to select state and city and a button to perform the search. The state drop-down is populated with values that were fetched in `run` block of application module **bloodBankApp**. Notice, that the city drop-down and the `Locate banks` button are disabled.

It makes sense to select state first and then load the city drop-down with list of cities available for the state selected. Also, once user selects a state, the button should be enabled to locate blood banks at state level. So, how do we achieve this dynamic behavior? Enter the controllers.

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
