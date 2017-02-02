In this tutorial, we're going to create a contact management app, much like the
[React Native version](https://github.com/ultimagriever/manager) that's already been created.

We'll start by fleshing out the application state.

## Determining Application State structure
Since our app is fairly straightforward, we're only going to have two pieces of state: `contacts`
and `contactForm`. The `contacts` piece of state will contain the contact list and whether it's
loading the list or not, while `contactForm` will contain the form data that will be submitted
by the user.

The app state will look more or less like this:
```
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
npm i -S redux react-redux
```

`npm i -S` is a shorthand for `npm install --save` that we'll use in this example.

Once the libraries have been installed, we'll create a directory called `reducers` where
we'll store our reducers.

#### Reducers
Reducers, in Redux, are functions responsible for modifying the application state. They receive
the current state object and an action object that represents how the state should change, then
return a **new state** reflecting those changes, instead of mutating the state outright.

In our app, we will have 2 reducers: one that will manage the `contacts` piece of state,
called `contactsReducer`, and one for `contactForm`, called `contactFormReducer`.
