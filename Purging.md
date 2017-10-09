## .purge(url)
As we can see in the Fastly's documentation;
> Instant Purging removes content from Fastly immediately so it can be refreshed from your origin servers.` 
#### Parameters

| Param |  Type  | Description          |
|-------|--------|----------------------|
| url   | String | Full path of the URL |

#### Example
```js
const Fastly = require("fastly-lib");
const fslib = new Fastly("your_api_key");

fslib.purge('https://example.com/path/to/image.jpg') 
// use .then() and catch() to capture the response or error.
...
```
## .purge_all(service_id)
Purge everything from a service.

#### Parameters
| Param      |  Type  | Description          |
|------------|--------|----------------------|
| service_id | String | ID of service        |

#### Example
```js
...
fslib.purge_all(service_id)
// use then() and catch()
```

## .purge_by_key(service_id, key)
#### Parameters
| Param      |  Type  | Description            |
|------------|--------|------------------------|
| service_id | String | ID of service          |
| key        | String | Surrogate key to purge |

#### Example
```js
fslib.purge_by_key('3xampl3s3rv1c3k3y', 'th3k3y')
...
```

## .purge_multiple(service_id, keys)
#### Parameters
| Param      |  Type  | Description            |
|------------|--------|------------------------|
| service_id | String | ID of service          |
| keys       | Array  | Array of keys(string)  |
#### Example
```js
fslib.purge_multiple('3xampl3s3rv1c3k3y', ['key_1', 'key_2', 'key_3'])
...
```

## .softpurge(url)
#### Parameters
| Param | Type | Description |
|-------|------|-------------|
| url | String | Full path of the URL |
#### Example
```js
fslib.softpurge('example.com/path/image.jpg')
    ...
```

## .softpurge_by_key(service_id, key)
#### Parameters
| Param      | Type   | Description            |
|------------|--------|------------------------|
| service_id | String | ID of service          |
| key        | String | Surrogate key to purge |
#### Example
```js
fslib.softpurge_by_key('3xampl3s3rv1c3k3y', 'th3k3y')
...
```