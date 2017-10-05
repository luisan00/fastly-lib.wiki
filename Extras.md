## .list_domains()
List of all domains associated with a Fastly account.

#### Parameters
None

#### Example
```js

fslib.list_domains()
  .then((res) => {
    // res -> we will obtain an object containing all domains.
  })
  .catch((err) => {
    // Do something in case of error.
  })
```
In case of success in the response, the object will have a structure as:
```js
 { domains: {
      count: 2,
      list:
        [ { version: 2,
            name: 'example.com',
            deleted_at: null,
            service_id: 's3rv1ce1d',
            created_at: '2017-09-22T13:06:33Z',
            comment: '',
            updated_at: '2017-09-22T13:06:33Z'
           }, { 
            locked: true,
            version: 1,
            name: 'example.com',
            ....
          } ]
    },
    services: {
      count: 1
    }
  }
```


