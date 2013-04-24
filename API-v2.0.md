## Common Notes

* Only JSON is supported
* All requests must be under "/api" namespace
* Once logged in, an API session expires in one week
* Session tokens are stored as encrypted cookies
* Any API call which is not under "/api" is deprecated and needs to be ported
* All API calls (except `/api/login`) MUST send the Cookie returned by `/api/login`

### for the complete API documentation take a look at the [Apigee interactive console](https://apigee.com/rapidftr/console/rapidftr)

## `POST /api/login`

### Purpose:

Entry point for using the API

### Input:

* `user_name`
* `password`
* `imei`
* `mobile_number` (optional)

### Output:

* `db_key` : Database unlock key for this IMEI
* `organisation` : User's organisation
* `language` : Default language of this server
* `verified` : Whether this user is verified or not

### HTTP Headers:

* HTTP "201 CREATED" if successful
* HTTP "401 UNAUTHORIZED" if wrong credentials
* HTTP "403 FORBIDDEN" if device is blacklisted
* `Cookie` : This contains an encrypted session token. This cookie must be returned for subsequent requests

### Cucumber Tests:

* `capybara_features/api/authentication.feature`

## `POST /api/logout`

### Purpose:

Destroy the active API session

### Input:

* `Cookie` header

### Output:

* Always outputs `true`
* Once this API is called, any further API requests must fail since the session will no longer be active

### Cucumber Tests:

* None yet
