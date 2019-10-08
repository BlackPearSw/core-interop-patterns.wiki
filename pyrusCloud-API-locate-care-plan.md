# pyrusCloud API - Locate a Core Care Plan

## Overview

Black Pear Core System (formerly eSP) provides the ability to create, update and share patient-centred care plans. Every care plan created is stored within Black Pear cloud based FHIR database, PyrusCloud. 
The PyrusCloud API can be used to allow authorized users to perform a patient lookup to determine if a care plan exists for a patient.

### Prerequisites

A Warden service user account with the following permissions:

- search:Patient
- Search:Document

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

This returns a [Bundle](http://www.hl7.org/fhir/DSTU2/bundle.html) of matching [Patient](http://www.hl7.org/fhir/DSTU2/patient.html) resources. Each represents an individual who has (or has had) a Care Plan held within the repository.

An example of a returned Patient resource is shown below.

```json
{
  "resourceType": "Bundle",
  "title": "Search result",
  "link": [
    {
      "rel": "self",
      "href": "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Patient?identifier=http://www.datadictionary.nhs.uk/data_dictionary/attributes/n/nhs/nhs_number_de.asp|3905355604&_count=10&page=1"
    }
  ],
  "entry": [
    {
      "id": "5d7648b51d950e07f4d45600",
      "link": [
        {
          "rel": "self",
          "href": "Patient/5d7648b51d950e07f4d45600/_history/0"
        }
      ],
      "updated": "2019-09-09T12:42:29.090Z",
      "category": [],
      "content": {
        "managingOrganization": {
          "identifier": {
            "value": "A29390",
            "system": "https://fhir.nhs.uk/Id/ods-organization-code"
          },
          "reference": "Organization/4882"
        },
        "identifier": [
          {
            "value": "3905355604",
            "system": "http://www.datadictionary.nhs.uk/data_dictionary/attributes/n/nhs/nhs_number_de.asp",
            "label": "NHS"
          }
        ],
        "address": [
          {
            "zip": "T11 1TT",
            "city": "Manchester",
            "line": [
              "1 Manchester Road",
              "Trafford"
            ],
            "text": "1 Manchester Road, Trafford, Manchester, T11 1TT",
            "use": "home"
          }
        ],
        "birthDate": "1928-12-12",
        "gender": {
          "coding": [
            {
              "code": "F",
              "system": "http://hl7.org/fhir/v3/vs/AdministrativeGender"
            }
          ]
        },
        "name": [
          {
            "prefix": [
              "Mrs"
            ],
            "given": [
              "Theresa",
              "Test"
            ],
            "family": [
              "Trafford"
            ],
            "text": "Mrs Theresa Test Trafford",
            "use": "official"
          }
        ],
        "extension": [
          {
            "valueCodeableConcept": {
              "text": "Regular",
              "coding": [
                {
                  "display": "Regular",
                  "code": "4",
                  "system": "http://www.e-mis.com/emisopen/MedicalRecord/StatusType/PatientType"
                }
              ]
            },
            "url": "http://fhir.blackpear.com/currentPatientType"
          },
          {
            "valueCodeableConcept": {
              "text": "Patient has presented",
              "coding": [
                {
                  "display": "Patient has presented",
                  "code": "1",
                  "system": "http://www.e-mis.com/emisopen/MedicalRecord/StatusType/Code"
                }
              ]
            },
            "url": "http://fhir.blackpear.com/currentRegistrationStatus"
          },
          {
            "valuePeriod": {
              "start": "2019-09-06"
            },
            "url": "http://fhir.blackpear.com/currentRegistrationPeriod"
          },
          {
            "valueString": "EMIS",
            "url": "http://fhir.blackpear.com/patientGPSystem"
          }
        ],
        "id": "500245",
        "resourceType": "Patient"
      }
    }
  ]
}
```


If you wish to see care plans for a patient then refer to the pyrusCloud API retrieve care plan guide here [Retrieve Care Plan](https://github.com/BlackPearSw/core-interop-patterns/wiki/pyrusCloud-API-retrieve-care-plan)



