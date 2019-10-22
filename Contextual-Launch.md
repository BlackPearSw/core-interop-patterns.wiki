Maturity
Draft Standard for Trial Use

Motivation
An application can be configured to launch another system within the context of a specific patient so that relevant information is displayed to the user without searching. Authn/authz credentials can be passed so that users are not forced to manage an additional identity.

For example, a browser launched to the url:

```
https://pyrusapps.blackpear.com/esp/#!/launch?patient=https://fhir.nhs.uk/Id/nhs-number|4123456789&birthdate=2001-12-25&location=https://fhir.nhs.uk/Id/ods-organization-code|<user org>&practitioner=https://fhir.blackpear.com/auth/user-identifier-system
|<user>&access_token=<jwt token>
```

would open on a screen displaying information for the patient with NHS number 4123456789, born on 25th Dec 2001 appropriate for the user making the request.

Prior to this call, the user would obtain an appropriate open id access token to use in the above request.  The <user> & <user org> parameter values would be known and constant for a user.  They could also be extracted from the open id token. 

