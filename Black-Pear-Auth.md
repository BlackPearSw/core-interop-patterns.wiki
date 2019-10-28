# Overview
Users do not wish to manage and use multiple credentials when navigating data held in disparate systems. At the same time, these systems must only provide access to authenticated and authorised users.

Black Pear offers an authn/authz service which will provide a user with a [JWT](https://tools.ietf.org/html/rfc7519) allowing access to Black Pear services via contextual launch or other mechanisms.

# Black Pear Auth
The Black Pear Auth service is an internet facing service available at https://auth.blackpear.com. 

It offers the following route

## `Authenticate`

**URL** : `/authenticate`

**Method** : `POST`

**Content-Type** : `application/x-www-form-urlencoded`

**Request body** : Url encoded containing the following key:value pairs

```
email: <user>
password: <password>
client_id: <user org>
connection: BPLicensing
grant_type: password
scope: openid email user_metadata app_metadata warden
```

The parameters `<user>` & `<user org>` along with an appropriate `<password>` will be provided by Black Pear.

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "success": true,
    "auth_token": "ey...==",
    "refresh_token": "ey...==",
    "days_until_password_expires": 100
}
```

The string contained within `auth_token` is the access token that may be used for access to Black Pear services.  It will typically have a TTL of 60 minutes.

## Unauthorized Response

**Code** : `401 Unauthorized`


