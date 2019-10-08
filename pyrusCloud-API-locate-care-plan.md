# pyrusCloud API - Locate a Core Care Plan

## Overview

Black Pear Core System (formerly eSP) provides the ability to create, update and share patient-centred care plans. Every care plan created is stored within Black Pear cloud based FHIR database, PyrusCloud. 
The PyrusCloud API can be used to allow authorized users to perform a patient lookup to determine if a care plan exists for a patient.

### Prerequisites

A Warden service user account with the following permissions:

- search:Patient
- Search:Document
- Read:Binary

Warden accounts are created by Black Pear upon request.

**Search for a Patient using NHS Number**

To search for all patients with NHS Number **3905355604**

```text
curl -X GET \

'https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Patient?identifier=http:%2F%2Fwww.datadictionary.nhs.uk%2Fdata_dictionary%2Fattributes%2Fn%2Fnhs%2Fnhs_number_de.asp%7C3905355604' \
-H 'Accept: */*' \
-H 'Accept-Encoding: gzip, deflate' \
-H 'Authorization: Basic ADD_BASIC_CREDENTIALS IN BASE64'
```

This returns a <a href="http://www.hl7.org/fhir/DSTU2/bundle.html">Bundle</a> of matching <a href="http://www.hl7.org/fhir/DSTU2/patient.html>Patient</a> resources. An example of a returned Patient resource is shown below.

```html
<script src="https://gist.github.com/bp-devops/fb2f25f2b66f6415d0b19db479322205.js"></script>
```


If you wish to see care plans for a patient then refer to the pyrusCloud API retrieve care plan guide here <a href="https://github.com/BlackPearSw/core-interop-patterns/wiki/pyrusCloud-API-retrieve-care-plan">Retrieve Care Plan</a>



