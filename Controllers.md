To create a controller, use the generate command.

```bash
lux generate controller user
```

After running the command above you should now have a controller with the name you provided in the `./app/controllers` directory.

```javascript
import { Controller, action } from 'lux-framework';

class UsersController extends Controller {

}

export default UsersController;
```

#### Actions

Out of the box when you create a controller you have all CRUD actions (index, show, create, update, destroy). These actions support pagination, filtering, and are highly optimized to only load the attributes and relationships you define in the relative serializer for your controller.

If your require a custom action, simply declare a function in the class body and decorate it with the `action` decorator.

```javascript
class UsersController extends Controller {
  @action
  myCustomAction(/* req, res */) {
    return /* something */;
  }
}
```

##### Action Decorator

The action decorator creates an iterable of Promises that executes middleware for the controller, and application controller in the order of which they are defined. This is why you don't have to call `next()` or access the response object;


##### Return Values

When creating a custom action it is expected that you return an array or object from the function rather than accessing the response object methods.

In the event that you wan't to handle the response on your own, it works just a raw Node http server.


#### Middleware

Middleware functions are added in the array assigned to the class property `beforeAction` and are executed in sequence.

```javascript
class UsersController extends Controller {
  beforeAction = [
    async function (req, res) {
      // Do something...
    }
  ];
}
```

Wan't to use or create a custom middleware library?

Great!

Here's how you tie it into the framework:

```javascript
import authenticateUser from 'my-custom-library';

class UsersController extends Controller {
  beforeAction = [
    authenticateUser,

    async function (req, res) {
      // Do something...
    }
  ];
}
```

##### Preventing a request from completing

To prevent a request from being completed within a middleware function, simply return `false`;

```javascript
class UsersController extends Controller {
  beforeAction = [
    async function (req, res) {
      return req.record === req.session.currentUser;
    }
  ];
}
```

If you return false it will result in a `401` unauthorized response.


#### Parameter Sanitization

For security, parameters passed to controller actions must have their key whitelisted in the array assigned to the class property `params`.

```javascript
class UsersController extends Controller {
  params = [
    'name',
    'email',
    'username'
  ];
}
```
