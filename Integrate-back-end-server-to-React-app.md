Now that we have a full-fledged API and database persistence ready, we need to wire our app to it.
In order to keep both the back-end server and the `create-react-app` server and our API running
at the same time, we will install a lib called `concurrently` in dev via `yarn`. The reason we're doing
it only in dev is because `react-scripts` won't be needed in production and the app will be served
by our Node.js server.

```bash
yarn add concurrently --dev
```

Once `concurrently` is installed, we will update the `start` script in our `package.json` file
to enable starting both the front and back end servers at the same time.

```bash
nano package.json
```

```javascript
...
"scripts": {
  "start": "concurrently \"react-scripts start\" \"node server.js\"",
...
```

This way, when we run `yarn start`, we will be booting up both servers at the same time.

## Retrieving data from the database

We've now reached a situation where we will need to make asynchronous calls to the server constantly
and update the Redux store with data coming from the MongoDB database. However, Redux as it comes
out-of-the-box doesn't support asynchronous calls, so we will need to include a Redux middleware
to handle such calls. This middleware is called `redux-thunk` and can be installed via `yarn`.

```bash
yarn add redux-thunk
```

`redux-thunk` allows us to return functions as well as objects in our action-creating functions.
The functions returned receive a function as an argument, `dispatch`, that's much like the
`mapDispatchToProps` function we always create when creating stateful components. Once `redux-thunk`
is installed, we need to include it in our `index.js` file.

```bash
nano src/index.js
```

```javascript
...
import { createStore, applyMiddleware } from 'redux';
import ReduxThunk from 'redux-thunk';
...
const store = createStore(reducer, {}, applyMiddleware(ReduxThunk));
...
```

Now we can call async functions and dispatch actions inside their callbacks by returning a function
instead of an object outright. Let's try creating a `CONTACT_FETCH` action.

```bash
nano src/actions/index.js
```

```javascript
...
export const contactFetch = () => dispatch => {
  fetch('http://localhost:8080/contacts')
    .then(response => response.json())
    .then(json => {    
      dispatch({
        type: 'CONTACT_FETCH',
        contacts: json
      });
    });
};
```

```bash
nano src/reducers/contactsReducer.js
```

```javascript
...
case 'CONTACT_FETCH':
  return {
      ...state,
    contactList: action.contacts
  };
...
```

Now that we have an action creator and our reducer is ready to populate `contactList`, it's time
to prep `ContactList` to list from the database. We will use a lifecycle method called `componentWillMount`
to call the `contactFetch` action and wait for the server to respond. Once it does, `ContactList`
will re-render with the items currently saved to the database.

```bash
nano src/containers/ContactList.js
```

```javascript
...
import { contactDelete, contactFetch } from '../actions';
...
class ContactList extends Component {
  componentWillMount() {
    this.props.onLoad();
  }
...
const mapDispatchToProps = dispatch => ({
  onClickDelete: index => dispatch(contactDelete(index)),
  onLoad: () => dispatch(contactFetch())
});
...
```

Run `yarn start`, then refresh the app. Nothing should show up, because our database is empty...
But we have a problem.

CORS (Cross-Origin Resource Sharing) is a security rule that browsers and servers enforce to avoid
unauthorized external access. Then you might ask yourself, "but I'm in `localhost`!" Well, you are,
but you have two different servers running in different ports and that violates the same-origin
policy. For this, we are going to proxy all local requests to the back-end server.

### Proxying to the back-end server

When we create a React app via `create-react-app`, it's actually wrapping a [Webpack](https://webpack.github.io/)
module bundler in a black box that handles all the configuration for us so that we don't have
to worry about doing too much setup to start developing our app. And, when we run `yarn start`
in dev, the app is actually running on a Webpack dev server with all the configuration necessary,
including hot reloading. That's why we have two servers in development, but only one in production.
This is also why we had to implement CORS only in development. But CORS isn't actually needed, since
Webpack has a feature called *server proxying* that points all local AJAX requests to the
address we provide.

Since Webpack is in a black box, we will provide the server address via `package.json`, which
Webpack reads and fetches information from.

```bash
nano package.json
```

```javascript
...
"scripts": {
  ...
},
"proxy": "http://localhost:8080"
...
```

Change the API endpoint to use port 3000:

```bash
nano src/actions/index.js
```
```javascript
...
export const contactFetch = () => dispatch => {
  fetch('/contacts')
    .then(response => response.json())
    .then(json => {
      dispatch({
        type: 'CONTACT_FETCH',
        contacts: json
      });
    });
};
```

Run `yarn start` again and the changes should reflect now.

Now we shouldn't have any issue regarding CORS. Run `yarn start` again and refresh the app. Still
not listing anything, but this time it's legit about the MongoDB collection being empty. Let's add
something to it via `curl` just so that we can see something listing on our screen.

```bash
curl -X POST -H "Content-Type: application/json" --data '{"name": "Jules", "email": "jules@example.com", "phone": "11111"}' http://localhost:8080/contacts
```

Refresh the app and you'll see a Jules on the list with number 1111 and e-mail jules@example.com.
Now that we have real persistence, we won't lose data between refreshes like previously through
this guide.

## Inserting to the database

The other actions are pretty much straightforward and little has to be done when it comes to
modifying the reducers, since they're working as expected. We just have to adjust the actions
to perform the requests then dispatch the actions when they're done.

```bash
nano src/actions/index.js
```

```javascript
...
export const contactFetch = () => dispatch => {
  fetch('/contacts')
    .then(response => response.json())
    .then(json => {
      dispatch({
        type: 'CONTACT_FETCH',
        contacts: json
      });
    });
};

export const contactAdd = contact => dispatch => {
  fetch('/contacts', {
    method: "POST",
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(contact)
  })
    .then(response => response.json())
    .then(() => dispatch({
      type: 'CONTACT_ADD',
      contact
    }));
};

export const contactEdit = contact => dispatch => {
  fetch(`/contacts/${contact.id}`, {
    method: "PUT",
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(contact)
  })
    .then(response => response.json())
    .then(() => dispatch({
      type: 'CONTACT_EDIT',
      contact
    }));
};

export const contactDelete = id => dispatch => {
  fetch(`/contacts/${id}`, {
    method: "DELETE"
  })
    .then(response => response.json())
    .then(() => dispatch({
      type: 'CONTACT_DELETE',
      id
    }));
};
```

Let's also refactor some changes to `contactsReducer` to reduce code repetition (following
the DRY principle).

```bash
nano src/reducers/contactsReducer.js
```

```javascript
const initialState = {
  contactList: [],
  loading: false
};

var index;

export const contactsReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'CONTACT_ADD':
      return {
        ...state,
        contactList: state.contactList.concat(action.contact)
      };
    case 'CONTACT_DELETE':
      index = findContactIndex(state, action.id);
      return {
        ...state,
        contactList: [
          ...state.contactList.slice(0, index),
          ...state.contactList.slice(index + 1)
        ]
      };
    case 'CONTACT_EDIT':
      index = findContactIndex(state, action.contact.id);
      return {
        ...state,
        contactList: [
          ...state.contactList.slice(0, index),
          action.contact,
          ...state.contactList.slice(index + 1)
        ]
      };
    case 'CONTACT_FETCH':
      return {
        ...state,
        contactList: action.contacts
      };
    default:
      return state;
  }
};

const findContactIndex = (state, id) => state.contactList.findIndex(c => c.id === id);
```

Refresh the app and test it to see if the changes reflect to the database.

Well, it seems that, when we update a record, it doesn't reflect immediately to the user, but,
when we refresh the page, we see the updates correctly. This is because `react-router` does not
actually refresh the page, it just pushes state to the browser history and changes the component
rendered to the screen by matching against the URI. This means that, after every dispatch call,
we need to add a `dispatch(contactFetch())` line to every other action callbacks to update the
Redux store with the new data. This, in turn, will force `ContactList` to re-render and show the
correct information.

Our `src/actions/index.js` should look like this:

```javascript
export const contactFormUpdate = ({ prop, value }) => ({
  type: 'CONTACT_FORM_UPDATE',
  payload: {
    prop,
    value
  }
});

export const contactFetch = () => dispatch => {
  fetch(`/contacts`)
      .then(response => response.json())
      .then(json =>
          dispatch({
            type: 'CONTACT_FETCH',
            contacts: json
          }));
};

export const contactFetchById = id => dispatch => {
  fetch(`/contacts/${id}`)
    .then(response => response.json())
    .then(json => {
      for (let key in json) {
        dispatch(contactFormUpdate({ prop: key, value: json[key] }));
      }
    });
};

export const contactAdd = contact => dispatch => {
  fetch(`/contacts`, {
    method: "POST",
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(contact)
  })
      .then(response => response.json())
      .then(() => {
        dispatch({
          type: 'CONTACT_ADD',
          contact
        });
        dispatch(contactFetch());
      });
};

export const contactEdit = contact => dispatch => {
  fetch(`/contacts/${contact.id}`, {
    method: "PUT",
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(contact)
  })
      .then(() => {
        dispatch({
          type: 'CONTACT_EDIT',
          contact
        });
        dispatch(contactFetch());
      });
};

export const contactDelete = id => dispatch => {
  fetch(`/contacts/${id}`, {
    method: "DELETE"
  })
      .then(() => {
        dispatch({
          type: 'CONTACT_DELETE',
          id
        });
        dispatch(contactFetch());
      });
};
```

Also, we don't need `uuid` anymore, so you can uninstall it at will.

## Refactoring `ContactList`

Now that we're exclusively using MongoDB IDs instead of indexes, we need to refactor `ContactList`
to pass these keys to the deletion button. The reducer will then search for the array index itself.

```bash
nano src/containers/ContactList.js
```

```javascript
...
<ul>
{
  this.props.contactList.map(({ id, name, phone, email }, index) => (
    <li key={index}>
      {name} - {phone} - {email} - 
      <Link
        to={`/edit/${id}`}
        className="btn btn-primary"
      >
        Edit
      </Link> - 
      <Button
        buttonType="btn-danger"
        onClick={() => this.props.onClickDelete(id)}
      >
        Delete
      </Button>
    </li>
  ))
}
</ul>
...
```

## Refactoring `ContactEdit`

Now that we have an actual database to fetch data from, instead of loading up the entire list
of contacts to `ContactEdit`'s state and looking for the desired contact on that list, we will
fetch the contact directly from the database. For that, we'll create a new function that will
automatically update the form state once the contact has been fetched.

```bash
nano src/actions/index.js
```

```javascript
...
export const contactFetchById = id => dispatch => {
  fetch(`/contacts/${id}`)
    .then(response => response.json())
    .then(json => {
      for (let key in json) {
        dispatch(contactFormUpdate({ prop: key, value: json[key] }));
      }
    });
};
...
```

Note that we haven't actually created a new action, instead we're dispatching an already
created action that just updates the form state.

Now, let's update the `ContactEdit` component to reflect these changes.

```bash
nano src/containers/ContactEdit.js
```

```javascript
...
import { contactFormUpdate, contactEdit, contactFetchById } from '../actions';
...
componentWillMount() {
  const { contactId } = this.props.params;  
  this.props.onLoad(contactId);
}
...
const mapStateToProps = state => ({
    ...state.contactForm
});

const mapDispatchToProps = dispatch => ({
  onLoad: id => dispatch(contactFetchById(id)),
  onChange: ({ prop, value }) => dispatch(contactFormUpdate({ prop, value })),
  onSubmit: contact => dispatch(contactEdit(contact))
});
...
```

Refresh the app and test it. You'll see that the changes are kept parallel between the Redux
state and the database.

```bash
git add .
git commit -m "Integrate app's front-end to back-end"
```

**Next step:** [Deploy to Heroku](/jp7internet/react-apz/wiki/Deploy-to-Heroku)
