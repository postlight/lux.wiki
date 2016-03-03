Models wrap a typical [Sequelize](http://docs.sequelizejs.com/en/latest/) model in a ES2015 class to provide a more modern syntax with a little sugar for somewhat cumbersome methods.

Model's are the heaviest part of this framework's API and because of that, most applications can get away with never having to call methods directly on models or model instances. The idea is to use the much more friendly controller, serializer, or model hook APIs instead.


To create a model, use the generate command.

```bash
fw generate model user
```


After running the command above you should now have a model with the name you provided in the `./app/models` directory.

```javascript
import { Model, DataTypes } from 'framework';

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
      type: DataTypes.STRING,
      allowNull: false,
      defaultValue: 'New Post'
    },

    isAdmin: {
      type: DataTypes.BOOLEAN,
      allowNull: false,
      defaultValue: false
    }
  };
}
```

The attributes `id`, `createdAt`, and `updatedAt` are automatically added to each model so there's no need to define id or timestamps.


##### Data Types

The `DataTypes` object is used to declare the type and column type of a particular attribute.

For more information about `DataTypes` checkout the section in the [Sequelize Docs](http://docs.sequelizejs.com/en/latest/docs/models-definition/#data-types.).


#### Associations

Declare your model's associations in an `associate` function within the object assigned to the `static` class property `classMethods`.

An object containing all of your app's models will be passed as the first and only object to the associate function.

```javascript
class User extends Model {
  static classMethods = {
    associate(db) {
      this.hasOne(db.Account);

      this.hasMany(db.Post);

      this.belongsTo(db.Location);

      this.belongsToMany(db.Group, {
        through: db.Subscription
      });
    }
  };
}
```

For more information on associations checkout the [Sequelize Docs](http://docs.sequelizejs.com/en/latest/docs/associations/).

#### Indices

Declare any columns you would like to index in an array assigned to the `static` class property `indices`.

```javascript
class User extends Model {
  static indices = [
    {
      unique: true,
      fields: [
        'email'
      ]
    },

    {
      name: 'users_non_unique',
      unique: false,
      fields: [
        'name',
        'createdAt',
        'updatedAt'
      ]
    }
  ];
}
```

For more information on indexing checkout the [Sequelize Docs](http://docs.sequelizejs.com/en/latest/docs/models-definition/#indexes).


#### Hooks

Use hooks to call a certain function in response to a transaction happening to a model instance.

To declare a hook, add an async function to the object assigned to the `static` class property `hooks` with the name of the hook you would like to target.

```javascript
class User extends Model {
  static hooks = {
    async afterCreate(instance) {
      // Send welcome email...
    }
  }
}
```

For more information on hooks checkout the [Sequelize Docs](http://docs.sequelizejs.com/en/latest/docs/hooks/#declaring-hooks).


#### Querying

In most apps you won't have to worry about querying because optimized database calls are automatically generated for CRUD operations with your model's controller based on which attributes and relationships you declare in your model's serializer.

All query methods return a `Promise`.


##### Finding a single record

To find a single record use the `Model.findRecord` class method.

```javascript
User
  .findRecord(1)
  .then(user => console.log(user));
// => {...user};
```


##### Finding multiple records that match a query

To find a single record use the `Model.query` class method.

```javascript
User
  .query({
    page: 1,
    limit: 10,
    sort: ['createdAt', 'ASC']
  })
  .then(users => console.log(users));
// => [...users];
```


#### Creating, Updating, and Destroying

There are no public APIs for creating or updating!
...Just kidding

Similar to querying it is a best practice not use these methods in your application. The controllers will already handle this for you and between model hooks and controller middleware you should be covered.

Create, update, and destroy methods return a `Promise`.


##### Creating

```javascript
User
  .createRecord(/* JSON API Resource Object */)
  .then(user => console.log(user));
// => {...user};
```


##### Updating

```javascript
User
  .findRecord(1)
  .then(user => user.updateRecord(/* JSON API Resource Object */))
  .then(user => console.log(user));
// => {...user};
```


##### Destroying

```javascript
User
  .findRecord(1)
  .then(user => user.destroyRecord())
  .then(user => console.log(user, 'no longer exists.'));
// => {...user} 'no longer exits';
```

For additional information on models checkout the [Sequelize Docs](http://docs.sequelizejs.com/en/latest/) submit an issue with what you would like to be documented.