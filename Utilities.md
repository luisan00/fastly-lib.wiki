## .content(url)
Return which version of a URL is cached on each edge server.
#### Parameters
| Param | Type   | Description                       |
|-------|--------|-----------------------------------|
| url   | String | Full URL to check on "all nodes." |
#### Example
```js
fslib.content('https://example.com/path/to/resource.jpg')
    .then()  // --> response.
    .catch() // --> error.
```
## .datacenters()
Return a list of datacenters.
#### Example
```js
fslib.datacenters()
    ...
```
## .docs()
Return all documents related to the Fasly's API.
```js
fslib.docs()
    ...
```
## .public_ip_list()
Return the list of public IP addresses for the Fastly network
#### Example
```js
fslib.public_ip_list()
    .then(res => console.log(res))
    .catch(err => /* do something in case of error*/ )
```