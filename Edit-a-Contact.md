Up until now, we have most of the CRUD functionalities going on: we can create new contacts,
delete existing contacts and list them to the screen. Now we need only one thing: to be able to
update contact data.

For that, we will cover mostly what's remaining in our guide: dynamic routes with `react-router`,
component lifecycle methods and more state manipulation with Redux.

## Wiring up `ContactForm` to support editing

Up until now, our `ContactForm` only supported creating new contacts, but now we have to break
it down into two new stateful components and a stateless component: `ContactEdit` and `ContactCreate`
will wrap `ContactForm`, which will become stateless, and each will have different states and
dispatching functions and will render at different routes.

Let's first split the `ContactCreate` component and make sure it still works as intended.

### Coming up with `ContactCreate`

```bash
nano src/components/ContactForm.js
```

```javascript
import React, { Component } from 'react';

export default class ContactForm extends Component {
  handleChange(event, prop) {
    const { value } = event.target;
    this.props.onChange({ prop, value });
  }
  
  render() {
    return (
      <div>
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
      </div>
    );
  }
}
```

```bash
mv src/containers/ContactForm.js src/containers/ContactCreate.js # Rename the previous form 
nano src/containers/ContactCreate.js
```

```javascript
...
import ContactForm from '../components/ContactForm';

class ContactCreate extends Component {
    handleSubmit() {
        const { name, phone, email } = this.props;

        this.props.onSubmit({ name, phone, email });
    }

    render() {
        return (
            <form className="form-horizontal">
                <ContactForm {...this.props} />
                <fieldset className="form-group">
                    <Link to="/" className="btn btn-primary" onClick={() => this.handleSubmit()}>Submit</Link>
                </fieldset>
            </form>
        );
    }
}
  
...

export default connect(mapStateToProps, mapDispatchToProps)(withRouter(ContactCreate));

```

Now let's fix the reference in our `App` component.

```bash
nano src/App.js
```

```javascript
...
import ContactCreate from './containers/ContactCreate';
...
          <Router path="/new" component={ContactCreate} />
...
```

Save, run `yarn start` and test the app to confirm the form is still working.

### Adding an unique identifier to the Contact object

In order to identify which record we're going to edit, we need a unique ID that sets the
contact records apart, since none of the fields are truly unique.

For that, we can use the `uuid` library that can be installed via `yarn`.

```bash
yarn add uuid
nano src/actions/index.js
```

```javascript
import uuid from 'uuid';
...
export const contactAdd = contact => ({
  type: 'CONTACT_ADD',
  contact: {
    id: uuid.v4(),
    ...contact
  }
});
...
```

### Coming up with `ContactEdit`

To implement the new update functionality, we need to create a new action, `CONTACT_EDIT`
with the updated contact as argument and wire it up on `contactsReducer`. Here's how we're
going to make it.

```bash
nano src/actions/index.js
```

```javascript
...
export const contactEdit = contact => ({
  type: 'CONTACT_EDIT',
  contact
});
```

```bash
nano src/reducers/contactsReducer.js
```

```javascript
...
    case 'CONTACT_EDIT':
      const index = state.contactList.findIndex(c => c.id === action.contact.id);
      return {
        ...state,
        contactList: [
          ...state.contactList.slice(0, index),
          action.contact,
          ...state.contactList.slice(index + 1)
        ]
      };
...
```

In the example above, we're looking for the index of the object that matches the unique ID
to the one that we provided through the action and sliding it into the new state.

Now let's come up with the `ContactEdit` stateful component. The route we will assign to `ContactEdit`
has a dynamic parameter that we can access in the component via `this.props.params`. In this example,
since we still don't have a backend server doing the database work for us, we will also include
the contact list in the state so we can perform a search, but it will be removed later on.

We will also use a component lifecycle method called `componentWillMount` that's automatically
called prior to the first time the component renders on the screen. Inside it, we will locate
the right contact based on the `contactId` passed via route (that we will create later) and
update the Redux state accordingly.

```bash
nano src/containers/ContactEdit.js
```

```javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { Link, withRouter } from 'react-router-dom';
import { contactFormUpdate, contactEdit } from '../actions';
import ContactForm from '../components/ContactForm';

class ContactEdit extends Component {
  componentWillMount() {
    const { contactId } = this.props.match.params;

    const contact = this.props.contactList.find(c => c.id === contactId);

    Object.keys(contact).forEach(key =>
      this.props.onChange({ prop: key, value: contact[key] });
    );
  }

  handleSubmit() {
    const { id, name, phone, email } = this.props;

    this.props.onSubmit({ id, name, phone, email });
  }

  render() {
    return (
      <form className="form-horizontal">
        <ContactForm {...this.props} />
        <fieldset className="form-group">
          <Link to="/" className="btn btn-primary" onClick={() => this.handleSubmit()}>Submit</Link>
        </fieldset>
      </form>
    )
  }
}

const mapStateToProps = state => ({
    ...state.contactForm,
    contactList: state.contacts.contactList
});

const mapDispatchToProps = dispatch => ({
  onChange: ({ prop, value }) => dispatch(contactFormUpdate({ prop, value })),
  onSubmit: contact => dispatch(contactEdit(contact))
});

export default connect(mapStateToProps, mapDispatchToProps)(withRouter(ContactEdit));
```

Now that the `ContactEdit` component is ready, we need to set up a route for it on `App`.

```bash
nano src/App.js
```

```javascript
...
import ContactEdit from './containers/ContactEdit';
...
<Route path="/edit/:contactId" component={ContactEdit} />
...
```

`/edit/:contactId` means that anything can go after `/edit/` and that value will be captured
by the component through `this.props.params.contactId`, which we did in the `ContactEdit`
component. So, everytime we need to edit a contact, we just need to pass the unique ID after
`/edit/` and `ContactEdit` will know it.

Now, let's include an edit link to the `ContactList` component.

```bash
nano src/containers/ContactList.js
```

```javascript
...
    <th colSpan={2}>&nbsp;</th>
  </tr>
</thead>
...
{
  this.props.contactList.map(({ id, name, phone, email }, index) => (
    <tr key={index}>
      ...
      <td>
        <Link to={`/edit/${id}`} className="btn btn-primary">Edit</Link>
      </td>
      <td>
        <Button
          buttonType="btn-danger"
          onClick={() => this.props.onClickDelete(index)}
        >
          Delete
        </Button>
      </td>
    </tr>
  ))
}
...
```

And, last but not least, reset the `contactForm` piece of state when the user finishes editing
a contact.

```bash
nano src/reducers/contactFormReducer.js
```

```javascript
...
case 'CONTACT_ADD':
case 'CONTACT_EDIT':
  return {
...
```

Save, run `yarn start` and test.

Now we have a complete CRUD... except we still don't have a database. Commit the changes and
let's do the next step.

```bash
git add .
git commit -m "Add an edit form and new routes to the app"
```

**Next step:** [Create a back-end server and database](/jp7internet/react-apz/wiki/Create-a-back-end-server-and-database)
