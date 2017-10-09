## .content(url)
This will return which version of a URL is cached on each edge server.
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
This will return a list of datacenters.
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