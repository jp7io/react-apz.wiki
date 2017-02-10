In this tutorial, we're going to create a contact management app, much like the
[React Native version](https://github.com/ultimagriever/manager) that's already been created.

We'll start by fleshing out the application state.

## Determining Application State structure
Our app is fairly straightforward: we're only going to have two pieces of state, `contacts`
and `contactForm`. The `contacts` piece of state will contain the contact list and whether it's
loading the list or not, while `contactForm` will contain the form data that will be submitted
by the user.

The app state will look more or less like this:
```javascript
{
  contacts: {
    contactList: [],
    loading: false
  },
  contactForm: {
    name: '',
    phone: '',
    email: ''
  }
}
```

### Redux
Since we're using Redux to manage app state, we will only have one 'global' state, shared by
the components connected to Redux. 

To use Redux in our app, we will need 2 libraries for starters: `redux` and `react-redux`.

```bash
yarn add redux react-redux
```

Once the libraries have been installed, we'll create a directory called `reducers` where
we'll store our reducers.

#### Reducers
Reducers, in Redux, are functions responsible for modifying the application state. They receive
the current state object and an action object that represents how the state should change, then
return a **new state** reflecting those changes, instead of mutating the state outright.

#### Actions
Actions, in Redux, are plain, common JavaScript options that, by definition, take a `type` that's
a string and, optionally, a payload that can be named at the discretion of the developer.

All actions in the application must have unique names, even though there's more than one reducer.

##### Example of an action
```javascript
{
  type: 'action_type',
  payload: 'value'
}
```

In our app, we will have 2 reducers: one that will manage the `contacts` piece of state,
called `contactsReducer`, and one for `contactForm`, called `contactFormReducer`.

#### Creating our reducers

```bash
mkdir src/reducers
nano src/reducers/contactsReducer.js
```

The reducer will contain a constant that's the initial state of the app, as described above,
and a function that will be responsible for returning new states based on actions passed to it.

Our final file will look like this:

```javascript
const initialState = {
  contactList: [],
  loading: false
}

export const contactsReducer = (state = initialState, action) => {
  switch (action.type) {
    default:
      return state;
  }
}
```

We're going to do the same for `contactFormReducer`.

```bash
nano src/reducers/contactFormReducer.js
```

```javascript
const initialState = {
  name: '',
  phone: '',
  email: ''
}

export const contactFormReducer = (state = initialState, action) => {
  switch (action.type) {
    default:
      return state;
  }
}
```

Note that the the initial states for both reducers coincide with the structure shown at the beginning
of the page.

#### Combining our reducers

In the beginning of the guide, we said the application would have a global state, yet we have
created 2 reducers, each with a different piece of state.
 
In order to create one state out of the 2 reducers we have created, we'll need to combine the
reducers using a function from the `redux` library called `combineReducers`.

`combineReducers` will return an object containing the states returned by the reducers passed
to it.

```bash
nano src/reducers/index.js
```

```javascript
import { combineReducers } from 'redux';
import { contactFormReducer } from './contactFormReducer';
import { contactsReducer } from './contactsReducer';

export default combineReducers({
  contacts: contactsReducer,
  contactForm: contactFormReducer
});
```

If we call the function returned by the `combineReducers` call we created, we would have the
same object shown at the beginning of the guide.

Let's commit our changes and head to the next step.
```
git add .
git commit -m "Add Redux libraries and create reducers"
```

**Next step:** [Setting Up the Application Store](/jp7internet/react-apz/wiki/Setting-Up-the-Application-Store)
