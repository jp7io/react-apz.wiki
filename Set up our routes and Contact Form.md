Now that we have our (empty) Contacts list wired up and running, we need to concoct a way to
create new contacts to populate our list and update the existing records.

In order to enable us to access the new `ContactForm` component we're going to create, we will
have to wire up application routes so we can skip through pages.

## React Router

We'll use a library called `react-router` to enable multiple pages on our app. It will, technically,
remain a SPA (Single Page Application), since `react-router` does not really make HTTP requests
when you switch between routes, but the routes will stay accessible if you access them directly.

Let's install `react-router` in our app.

```bash
npm i -S react-router@4.0.0-alpha.6
```

`react-router` in its `4.0.0-alpha.6` version uses React components to structure the routes.
We wrap the application in a `Router` higher-order component, then we set up the routes by
calling the components within a `Match` component that's responsible for comparing the current
URL of the page and the pattern passed to it and determining whether the component should be
rendered.

Let's do it with our app and associate the root path (`/`) to `ContactList`.

```bash
nano src/index.js
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import Router from 'react-router/BrowserRouter';
import reducer from './reducers';
import App from './App';
import './index.css';

const store = createStore(reducer);

ReactDOM.render(
    <Provider store={store}>
      <Router>
        <App />
      </Router>
    </Provider>,
    document.getElementById('root')
);
```

```bash
nano src/App.js
```

```javascript
import React, { Component } from 'react';
import Match from 'react-router/Match';
import logo from './logo.svg';
import ContactList from './containers/ContactList';
import './App.css';

class App extends Component {
  render() {
    return (
      <div className="App">
        <div className="App-header">
          <img src={logo} className="App-logo" alt="logo" />
          <h2>Contact List</h2>
        </div>
        <div className="App-intro">
          <Match exactly pattern="/" component={ContactList} />
        </div>
      </div>
    );
  }
}

export default App;
```

Now access [http://localhost:3000](http://localhost:3000) and see that our app is still working
the exact same way as before, except if we try to access, for instance, [http://localhost:3000/asdf](http://localhost:3000/asdf),
our `ContactList` won't be rendered.

As a matter of fact, since `ContactList` is not being rendered yet, let's add a header to it just
to ensure it's actually rendering, instead of us assuming and having to check the console if it's
indeed there.

```bash
nano src/containers/ContactList.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';

class ContactList extends Component {
  render() {
    return (
        <div>
          <h1>Contacts</h1>
          <ul>
            {
              this.props.contactList.map(({ name, phone, email }) => (
                  <li>{name} - {phone} - {email}</li>
              ))
            }
          </ul>
        </div>
    );
  }
}

const mapStateToProps = state => ({
  ...state.contacts
});

const mapDispatchToProps = dispatch => ({});

export default connect(mapStateToProps, mapDispatchToProps)(ContactList);
```

Now we can see a big "Contacts" header signaling that our component is, indeed, working and being
rendered.

Next, we'll add a link above the contacts list pointing to a "Create Contact" page.

```bash
nano src/containers/ContactList.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import Link from 'react-router/Link';

class ContactList extends Component {
  render() {
    return (
        <div>
          <h1>Contacts</h1>
          <Link to="/new">
            Create new Contact
          </Link>
          <ul>
            {
              this.props.contactList.map(({ name, phone, email }) => (
                  <li>{name} - {phone} - {email}</li>
              ))
            }
          </ul>
        </div>
    );
  }
}

const mapStateToProps = state => ({
  ...state.contacts
});

const mapDispatchToProps = dispatch => ({});

export default connect(mapStateToProps, mapDispatchToProps)(ContactList);
```

If we click the link we created, our component will vanish. That's because we instructed the
router to match *exactly* the `/` route in order to render the `ContactList` component. Had we
not added the `exactly` prop to the `Match` component, we would still see the `ContactList`
component rendered. But we don't want the list showing up while we're creating or editing a
contact, so we set it up to render only when the current route is `/`.

## Create the `ContactForm` component

```bash
nano src/containers/ContactForm.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';

class ContactForm extends Component {
  render() {

  }
}

const mapStateToProps = state => ({
    ...state.contactForm
});

const mapDispatchToProps = dispatch => ({

});

export default connect(mapStateToProps, mapDispatchToProps)(ContactForm);
```

Since we're going to actually submit the form and perform changes to the application state,
we need to implement actions and how our reducers will modify the state based on those actions.

### Creating Actions

A good practice to follow when creating actions is to have a function receive as arguments whatever
payload the action needs to pass to the reducer and return the action object with the appropriate type
and payload. This ensures that you're always using the right action type for what you want to do.

```bash
mkdir src/actions
nano src/actions/index.js
```

```javascript
export const contactFormUpdate = ({ prop, value }) => ({
  type: 'contact_form_update',
  payload: {
    prop,
    value
  }
});

export const contactAdd = contact => ({
  type: 'contact_add',
  contact
});
```

The first function, `contactFormUpdate`, receives as argument an object with keys `prop` and
`value` and returns an object with type `contact_form_update` and a payload with the same object
passed as argument. In that case, we used ES6 enhanced object literals to extract the object
keys as variables. It's the shorthand for `(object) => const { prop, value } = object;`.

The second function takes a `contact` argument and returns an action with type `contact_add` and
a payload of `contact: contact`, again using enhanced object literals to simplify code.

Now, our reducers need to deal with these actions the right way.

```bash
nano src/reducers/contactFormReducer.js
```

```javascript
const initialState = {
  name: '',
  phone: '',
  email: ''
};

export const contactFormReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'contact_form_update':
      return {
          ...state,
          [action.payload.prop]: action.payload.value
      };
    default:
      return state;
  }
};
```

**IMPORTANT:** Reducers must *never, ever* mutate the state. They must always return a *new* object
representing the state with whatever values it had previously and new values stemming from actions.

That being, in our example, we returned a new object with all the original values of whatever state
our application was *and* the new values passed to the action. The `[action.payload.prop]` shown in the
return statement is actually ES6 key interpolation, a feature where whatever value `action.payload.prop`
has will be the object key in the example above. We're doing this so that we're not required to
create a different action for each key present in the piece of state `contactFormReducer` is
responsible for. Right now we only have three keys (`name`, `phone` and `email`), but what if our app
grows and we suddenly have 20 keys? Do we really need 20 different actions just to deal with value
updating? But I digress.

Now on to the `contact_add` action. 

```bash
nano src/reducers/contactsReducer.js
```

```javascript
const initialState = {
  contactList: [],
  loading: false
};

export const contactsReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'contact_add':
      return {
          ...state,
        contactList: state.contactList.concat(action.contact)
      };
    default:
      return state;
  }
};
```

I know I might have said this before, but it's imperative that action names are *unique* across
your app, because, whenever an action is dispatched by Redux, Redux calls every reducer with the
action dispatched and, if there's more than one reducer calling the same action, they will all
perform changes to the state and your app might become unpredictable.

Now, on to `ContactForm`.

```bash
nano src/containers/ContactForm.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';

class ContactForm extends Component {
  handleChange(event, prop) {
    const { value } = event.target;
    this.props.onChange({ prop, value });
  }
  
  handleSubmit() {
    const { name, phone, email } = this.props;
    
    this.props.onSubmit({ name, phone, email });
  }
  
  render() {
    <form>
      <div>
        <label>Name</label>
        <input type="text" value={this.props.name} onChange={event => this.handleChange(event, 'name')}  />
      </div>
      <div>
        <label>Phone</label>
        <input type="text" value={this.props.phone} onChange={event => this.handleChange(event, 'phone')}  />
      </div>
      <div>
        <label>E-mail</label>
        <input type="email" value={this.props.email} onChange={event => this.handleChange(event, 'email')}  />
      </div>
      <div>
        <button type="submit" onClick={() => this.handleSubmit()}></button>
      </div>
    </form>
  }
}

const mapStateToProps = state => ({
    ...state.contactForm
});

const mapDispatchToProps = dispatch => ({

});

export default connect(mapStateToProps, mapDispatchToProps)(ContactForm);
```

Now, where are the `onChange` and `onSubmit` props that we're calling, but they seem to come
out of nowhere?

Well, for now, they kinda are, since we haven't implemented them yet. But, since they rely on
actions being dispatched to reducers, now we actually need the `mapDispatchToProps` to return
something other than just an empty object. `mapDispatchToProps` receives a `dispatch` argument
that's actually a function that will take the action object and call the reducers passing that
action as the `action` argument.

Let's have the `ContactForm` component call our actions, then.

```bash
nano src/containers/ContactForm.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { contactFormUpdate, contactAdd } from '../actions';

class ContactForm extends Component {
  handleChange(event, prop) {
    const { value } = event.target;
    this.props.onChange({ prop, value });
  }

  handleSubmit() {
    const { name, phone, email } = this.props;

    this.props.onSubmit({ name, phone, email });
  }

  render() {
    return (
        <form>
          <div>
            <label>Name</label>
            <input type="text" value={this.props.name} onChange={event => this.handleChange(event, 'name')}  />
          </div>
          <div>
            <label>Phone</label>
            <input type="text" value={this.props.phone} onChange={event => this.handleChange(event, 'phone')}  />
          </div>
          <div>
            <label>E-mail</label>
            <input type="email" value={this.props.email} onChange={event => this.handleChange(event, 'email')}  />
          </div>
          <div>
            <button type="submit" onClick={() => this.handleSubmit()}></button>
          </div>
        </form>
    );
  }
}

const mapStateToProps = state => ({
    ...state.contactForm
});

const mapDispatchToProps = dispatch => ({
  onChange: values => dispatch(contactFormUpdate(values)),
  onSubmit: contact => dispatch(contactAdd(contact))
});

export default connect(mapStateToProps, mapDispatchToProps)(ContactForm);
```

Well, it's not rendering to the screen yet when we go to `/new`, so let's set the route up.

```bash
nano src/App.js
```

```javascript
...
<Match exactly pattern="/" component={ContactList} />
<Match pattern="/new" component={ContactForm} />
...
```

In this example we don't need to add the `exactly` prop to the `/new` route, since we're
not adding any new sub-routes to `/new`.

But our form looks so ugly! Let's style it a little bit using the `bootstrap` CSS framework
that, for our commodity, is hosted on a CDN we can use for free.

```bash
nano public/index.html
```

```html
<head>
    ...
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="shortcut icon" href="%PUBLIC_URL%/favicon.ico">
    <link
        href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css"
        rel="stylesheet"
        integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u"
        crossorigin="anonymous"
    />
    ...
</head>
```

Now let's restyle our `ContactForm` and our `App` components, so they look more like a Bootstrap
app.

```bash
nano src/containers/ContactForm.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { contactFormUpdate, contactAdd } from '../actions';

class ContactForm extends Component {
  handleChange(event, prop) {
    const { value } = event.target;
    this.props.onChange({ prop, value });
  }

  handleSubmit() {
    const { name, phone, email } = this.props;

    this.props.onSubmit({ name, phone, email });
  }

  render() {
    return (
        <form className="form-horizontal">
          <fieldset className="form-group">
            <label htmlFor="name">Name</label>
            <input type="text" id="name" className="form-control" value={this.props.name} onChange={event => this.handleChange(event, 'name')} placeholder="e.g. John Doe"  />
          </fieldset>
          <fieldset className="form-group">
            <label htmlFor="phone">Phone</label>
            <input type="text" id="phone" className="form-control" value={this.props.phone} onChange={event => this.handleChange(event, 'phone')} placeholder="(111) 111-111"  />
          </fieldset>
          <fieldset className="form-group">
            <label htmlFor="email">E-mail</label>
            <input type="email" id="email" className="form-control" value={this.props.email} onChange={event => this.handleChange(event, 'email')} placeholder="john.doe@example.com"  />
          </fieldset>
          <fieldset className="form-group">
            <button type="submit" className="btn btn-primary" onClick={() => this.handleSubmit()}>Submit</button>
          </fieldset>
        </form>
    );
  }
}

const mapStateToProps = state => ({
    ...state.contactForm
});

const mapDispatchToProps = dispatch => ({
  onChange: values => dispatch(contactFormUpdate(values)),
  onSubmit: contact => dispatch(contactAdd(contact))
});

export default connect(mapStateToProps, mapDispatchToProps)(ContactForm);
```

```bash
nano src/App.js
```

```javascript
import React, { Component } from 'react';
import Match from 'react-router/Match';
import logo from './logo.svg';
import ContactList from './containers/ContactList';
import ContactForm from './containers/ContactForm';
import './App.css';

class App extends Component {
  render() {
    return (
      <div style={{ margin: 20 }}>
        <h2>Contacts Manager</h2>
        <div className="container">
          <Match exactly pattern="/" component={ContactList} />
          <Match pattern="/new" component={ContactForm} />
        </div>
      </div>
    );
  }
}

export default App;
```

Save, run `npm start` and try inserting a new contact. You'll notice that the app didn't
bring us back to the initial page. This is where we will adapt our form submit button to be a
link instead of a button, which, when clicked, will dispatch our `contact_add` action.

```bash
nano src/containers/ContactForm.js
```

```javascript
...
import Link from 'react-router/Link';
...
render() {
  ...
      <input type="email" id="email" className="form-control" value={this.props.email} onChange={event => this.handleChange(event, 'email')} placeholder="john.doe@example.com"  />
    </fieldset>
    <fieldset className="form-group">
      <Link to="/" className="btn btn-primary" onClick={() => this.handleSubmit()}>Submit</Link>
    </fieldset>
   ...
}
...
```

This will point us to the `ContactList` page again, while showing us a new item in our bulleted
list showing the new contact's name, phone and e-mail. Try adding other contacts before going
to the next step.

**Next step:** [Deleting a Contact from the Contact List](/ultimagriever/react-apz/wiki/Deleting-a-Contact-from-the-Contact-List)
