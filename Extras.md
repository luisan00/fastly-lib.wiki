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
      count: 3,
      list: []
    },
    services: {
      count: 2
    }
  }
```


