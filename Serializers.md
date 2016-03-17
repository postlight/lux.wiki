Serializers are how you declare attributes and relationships to include in server responses.

To create a serializer, use the generate command.

```bash
lux generate serializer user
```

After running the command above you should now have a model with the name you provided in the `./app/serializers` directory.

```javascript
import { Serializer } from 'lux-framework';

class UsersSerializer extends Serializer {

}

export default UsersSerializer;
```

#### Attributes

Attributes are added to your serializer within the array assigned to the class property `attributes`.

```javascript
class UsersSerializer extends Serializer {
  attributes = [
    'name',
    'email',
    'username',
    'createdAt',
    'updatedAt'
  ];
}
```


#### Associations

Associations are added to your serializer within the array assigned to the class property `hasOne` or `hasMany` depending on the type of association.

Serializers do not need to know about ownership.

* `hasOne` is used for `hasOne` and `belongsTo` associations.
* `hasMany` is used for `hasMany` and `belongsToMany`.

```javascript
class UsersSerializer extends Serializer {
  attributes = [
    'name',
    'email',
    'username',
    'createdAt',
    'updatedAt'
  ];

  hasOne = [
    'account',
    'location'
  ];

  hasMany = [
    'posts',
    'groups'
  ];
}
```