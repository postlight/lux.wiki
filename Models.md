Models wrap a typical [node-orm2](https://github.com/dresende/node-orm2) model in a ES2015 class to provide a more modern syntax.

To create a model, use the generate command.

```bash
lux generate model user
```

After running the command above you should now have a model with the name you provided in the `./app/models` directory.

```javascript
import { Model } from 'lux-framework';

class User extends Model {

}

export default User;
```

#### Attributes

Declare your model's attributes in an object assigned to the `static` class property `attributes`.

```javascript
class User extends Model {
  static attributes = {
    name: {
      type: 'text',
      required: true,
      defaultValue: 'New User'
    },

    isAdmin: {
      type: 'boolean',
      required: true,
      defaultValue: false
    }
  };
}
```

The attributes `id`, `createdAt`, and `updatedAt` are automatically added to each model so there's no need to define id or timestamps.

#### Associations

Declare your model's associations in an object assigned to the `static` class property `hasOne` or `hasMany`.

```javascript
class User extends Model {
  static hasOne = {
    account: {
      model: 'account',
      reverse: 'user'
    }
  };

  static hasMany = {
    posts: {
      model: 'post',
      reverse: 'author'
    }
  };
}
```

#### Hooks

Use hooks to call a certain function in response to a transaction happening to a model instance.

To declare a hook, add an async function to the object assigned to the `static` class property `hooks` with the name of the hook you would like to target.

```javascript
class User extends Model {
  static hooks = {
    async afterCreate() {
      // Send welcome email...
    }
  }
}
```