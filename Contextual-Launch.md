# Overview

An application can be configured to launch another system within the context of a specific patient so that relevant information is displayed to the user without searching. Authn/authz credentials can be passed so that users are not forced to manage an additional identity.

For example, a browser launched to the url:

```
https://pyrusapps.blackpear.com/esp/#!/launch?patient=https://fhir.nhs.uk/Id/nhs-number|4123456789&birthdate=2001-12-25&location=https://fhir.nhs.uk/Id/ods-organization-code|<user org>&practitioner=https://fhir.blackpear.com/auth/user-identifier-system|<user>&access_token=<jwt token>
```

would open on a screen displaying information for the patient with NHS number 4123456789, born on 25th Dec 2001 appropriate for the user making the request.

Prior to this call, the user would obtain an appropriate open id access token to use in the above request.  The `<user>` & `<user org>` parameter values would be known and constant for a user.  They could also be extracted from the access token.

# Access Tokens
[See here](https://github.com/BlackPearSw/core-interop-patterns/wiki/Black-Pear-Auth) for details of suitable access tokens.

# Black Pear Application
This refers to the Black Pear web application launched in context.

## Supported search parameters

| **Name**  | **Type**   | **Description**   |
|---|---|---|
| patient      | [token](https://www.hl7.org/fhir/search.html#token)   | [identifier](https://www.hl7.org/fhir/datatypes.html#Identifier) for the patient  |
| birthdate    | [date](https://www.hl7.org/fhir/search.html#date)     | birthdate of the patient. Must be a date.  |
| location     | [token](https://www.hl7.org/fhir/search.html#token)    | [identifier](https://www.hl7.org/fhir/datatypes.html#Identifier) of the organisation or site of the practitioner launching the app  |
| practitioner | [token](https://www.hl7.org/fhir/search.html#token)    | [identifier](https://www.hl7.org/fhir/datatypes.html#Identifier) of the practitioner launching the app  |
| exp          | [date](https://www.hl7.org/fhir/search.html#date)         | identifies the expiration time on or after which the url MUST NOT be launched. Comparator prefixes (eq, ne, etc) must not be used. Must be a dateTime. |
| nbf          | [date](https://www.hl7.org/fhir/search.html#date)         | identifies the time before which the url MUST NOT be launched. Comparator prefixes (eq, ne, etc) must not be used. Must be a dateTime |
| access_token | [string](https://www.hl7.org/fhir/search.html#string)     | [JWT](http://jwt.io/) corresponding to an access_token from a supported identity provider  |
serviceId | GUID | Identifies the warden serviceId to launch to. This avoids presenting the user with a service picker if they have multiple services assigned to them.|

Implementations will:

Implementations must:
- reject requests where `patient` and `birthdate` parameters are missing or unrecognised
- reject requests where the `location` parameter is missing or unrecognised
- reject requests where the `practitioner` parameter is does not match the user after authentication
- support `patient` parameter where system=`https://fhir.nhs.uk/Id/nhs-number`
- support `location` parameter where system=`https://fhir.nhs.uk/Id/ods-organization-code`
- reject requests outside the bounds of the exp and nbf parameters where these are provided. Processing follows the rules for [JWT exp/nbf claims](https://tools.ietf.org/html/rfc7519#section-4.1)
- reject requests where `access_token` is from an invalid issuer, has expired or fails signature validation.

Implementations may support:
- `patient` parameter with other systems, subject to local agreement
- `location` parameter where system=`https://fhir.nhs.uk/Id/ods-site-code`
- `location` parameter with other systems, subject to local agreement
- additional parameters as necessary for best UX, subject to local agreement.

### Display
- System must only display information relevant to the practitioner and location
- If practitioner and/or location are invalid, system must display an error message. System may then direct user to a logon screen if appropriate.
- System must display information relevant to the patient, including a banner containing sufficient information to allow user to verify that correct patient is displayed. Patient banner should follow [NHS CUI guidelines](https://digital.nhs.uk/data-and-information/information-standards/common-user-interface-cui).
- If patient cannot be found, system must display an error message.
- System must not allow user to change context (practitioner, location, patient) if it has been launched in context.

## Launcher
Launcher is the system determining the context and launching the app
