# Overview
Users do not wish to manage and use multiple credentials when navigating data held in disparate systems. At the same time, these systems must only provide access to authenticated and authorised users.

Black Pear offers an authn/authz service which will provide a user with a [JWT](https://tools.ietf.org/html/rfc7519) allowing access to Black Pear services via contextual launch or other mechanisms.

# Black Pear Auth
The Black Pear Auth service is an internet facing service available at https://auth.blackpear.com.  It offers a single request method & route:

## `POST` `/authenticate`
A request should be sent in `application/x-www-form-urlencoded` format containing the following key/value pairs:

```
email: <user>
password: <password>
client_id: <user org>
connection: BPLicensing
grant_type: password
scope: openid email user_metadata app_metadata warden
```

The parameters `<user>` & `<user org>` along with an appropriate `<password>` will be provided by Black Pear.

A successful response to the request will be in `application/json` form with status code `200`.  The response body will be of the form:
```
{
    "success": true,
    "auth_token": "ey...==",
    "refresh_token": "ey...==",
    "days_until_password_expires": 100
}
```

The string contained within `auth_token` is a JWT that may be used for access to Black Pear services.

If the request to the server is rejected, the response will have status code `401`.


