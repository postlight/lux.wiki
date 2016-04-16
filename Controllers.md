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

*Note:* Do not use arrow functions for middleware added to `beforeAction`. These middleware functions are called with the context of the Controller. Using an arrow function will override the `this` context to be the array containing the middleware rather than the controller itself.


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


#### Pagination

Pagination is enabled by default for the Controller's `index` action.

To retrieve a given page, use the `page={number}` query param.

**Example:** `/posts?page=2`.

To limit results to a certain size per page, use the `limit={number}` query param.

**Example:** `/posts?page=2&limit=5`.


##### Default & Max Per Page

Currently to implement a default or max per page (`limit`) value, you have to write a middleware function. Before `0.0.1` stable is released there will be a value you can declare on your Controller such as `maxPerPage = 50;` and `defaultPerPage = 10;`


#### Sorting

By default, sorting is enabled on the Controller's `index` route with ALL of your Controller's Model's attributes.

The default sort attribute for a Lux Controller when referenced on the server is `createdAt` and `created-at` respectively on the client.

To sort a Controller's response, use the `sort` query param.

**Example:** `/posts?sort=name`

To sort in descending order, prefix the sort attribute with `-`.

**Example:** `/posts?sort=-name`

To explicitly define what you can and can't sort by, declare the attributes in an array of strings as the Controller's `sort` property.

```javascript
class PostsController extends Controller {
  sort = [
    'name',
    'createdAt',
    'updatedAt'
  ];
}
```


#### Filtering

By default, filtering is enabled on the Controller's `index` route with ALL of your Controller's Model's attributes.

To filter a Controller's response, use the `filter` query param.

**Example:** `/tasks?filter[completed]=true`

To explicitly define what you can and can't filter by, declare the attributes in an array of strings as the Controller's `filter` property.

```javascript
class TasksController extends Controller {
  filter = [
    'completed'
  ];
}
```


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


#### Overriding Built-In Actions

Built-In actions bring a bit of magic that make Lux favor middleware functions and model hooks rather than overriding a built-in action. To keep SQL queries concise and fast, requests made to any built-in action will only `SELECT` attributes and relationships defined in the Serializer relative to the Controller.

**Examples**

You want to apply a custom filter to all requests to a Controller's `index` route.

```javascript
class PostsController extends Controller {
  beforeAction = [
    async function (req, res) {
      const { method, url: { pathname } } = req;
      
      if (method === 'GET' && pathname === '/notifications') {
        Object.assign(req.params.filter, {
          isPublic: true
        });
      }
    }
  ];
}
```

You want to disable the `destroy` action but still want to use `resource` to define your Controller's routes.

```javascript
class PostsController extends Controller {
  beforeAction = [
    async function (req, res) {
      const { method } = req;

      if (method === 'DELETE') {
        return false;
      }
    }
  ];
}
```

If you still want to override a built-in action you are free to do so but it is considered an anti-pattern.