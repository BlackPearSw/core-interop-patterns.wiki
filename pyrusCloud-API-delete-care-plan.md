Migrated to https://wiki.blackpear.com/engineers_procedures/core_care_plans/SOP_delete_patient

# SOP – Deletion of patient and care plan from pyrusCloud 

## Introduction

On rare occasion there may be a need for a patient and their Core care Plans to be deleted from pyrusCloud, for example when a test patient was added to a live GP practice and a care plan created from this record. At present there is no user option within Core Care Pans to delete a care plan, only to close the care plan which does not remove this from prusCloud. 

**THIS SOP MUST ONLY BE USED WHERE PATIENT AND ASSOCIATED RECORDS ARE TO BE DELETED AND A DATA CONTROLLER FOR THE RESPONSIBLE ORGANISATION HAS PROVIDED WRITTEN INSTRUCTIONS AGREEING THE PERMANENT DELETION OF THE RECORDS.**

### Resources 

There are 3 FHIR resources that need to be removed from pyrusCloud: 

- Patient 
- Document 
- Binary 

These form the complete the components that make up the patients care plan. 

### Pre-requisites

- Warden Service Account
- Superuser role
- Postman or similar

#### Warden Service Account

A warden service account is required to access pyrusCloud via the REST API and must be added to the service that the patient is assigned to. This will provide API access to the resources that contain the care plan and the patient demographics. A new superuser role 
will need to be added to the service account to authorize read and delete permissions.

The superuser role must include the following FHIRClaims for each resource:

- read:Patient
- read:Document
- read:Binary
- search:Patient
- search:Document
- delete:Patient
- delete:Document
- delete:Binary
 
 These permissions will provide the ability to carry out the steps in this SOP.

#### Step 1 - Identify the Patient**

The patient record can be identified using a FHIR search interaction using the patients NHS number. Although this is a unique identifier, it is recommended that the patients date of birth also be included to add an additional parameter to validate the NHS number does belong to the target patient. 


```xml
https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Patient?identifier=http://www.datadictionary.nhs.uk/data_dictionary/attributes/n/nhs/nhs_number_de.asp|2670600409&birthdate=1950-01-01 
```

This will return a FHIR Bundle that should contain a single patient entry inside the bundle. An example is shown below.

```xml
{
    "resourceType": "Bundle",
    "title": "Search result",
    "link": [
        {
            "rel": "self",
            "href": "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Patient?identifier=http://www.datadictionary.nhs.uk/data_dictionary/attributes/n/nhs/nhs_number_de.asp|2670600409&birthdate=1950-01-01&_count=10&page=1"
        }
    ],
    "entry": [
        {
            "id": "5e8c7c722b730d07e5bd90c7",
            "link": [
                {
                    "rel": "self",
                    "href": "Patient/5e8c7c722b730d07e5bd90c7/_history/0"
                }
            ],
            "updated": "2020-04-07T13:13:22.583Z",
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
                        "value": "2670600409",
                        "system": "http://www.datadictionary.nhs.uk/data_dictionary/attributes/n/nhs/nhs_number_de.asp",
                        "label": "NHS"
                    }
                ],
                "address": [
                    {
                        "city": "Somewhereville",
                        "line": [
                            "5 The Avenue"
                        ],
                        "text": "5 The Avenue, Somewhereville",
                        "use": "home"
                    }
                ],
                "birthDate": "1950-01-01",
                "gender": {
                    "coding": [
                        {
                            "code": "M",
                            "system": "http://hl7.org/fhir/v3/vs/AdministrativeGender"
                        }
                    ]
                },
                "name": [
                    {
                        "prefix": [
                            "Mr"
                        ],
                        "given": [
                            "Han"
                        ],
                        "family": [
                            "Solo"
                        ],
                        "text": "Mr Han Solo",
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
                            "start": "2020-04-07"
                        },
                        "url": "http://fhir.blackpear.com/currentRegistrationPeriod"
                    },
                    {
                        "valueString": "EMIS",
                        "url": "http://fhir.blackpear.com/patientGPSystem"
                    }
                ],
                "id": "500265",
                "resourceType": "Patient"
            }
        }
    ]
}
```

The value that we need to find is the `id` that will identify the `Patient` record that holds demographic information. This will be used to access the `Patient` record as an instance and not as a `searchset` result from a `Bundle`.

In our example the value is show in the example below:

```xml
"entry": [
        {
            "id": "5e8c7c722b730d07e5bd90c7",
```

The `id` value is used to access the `Patient` record the following interaction:

```xml
GET https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Patient/5e8c7c722b730d07e5bd90c7
```

This interaction will be used to confirm we have the correct `Patient` record **before** the delete interaction is performed.

Confirm the patient record matches the intended patient to be deleted and make a note of the `id` for future use.

#### Step 2 - Identify the Document

The next step requires being able to identify any `Documents` that the patient may have, which will need to be deleted as part of the process. There may be more than one care plan that exists for a patient. If the task is to delete the patient and all care plans, each `Document` will need to be identiifed.

Using the `id` from the `Patient` record we can identify any `Document` that exists for this patient using the following interaction:

```xml
GET https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Document?subject:Patient=5e8c7c722b730d07e5bd90c7
```

This will return a `Bundle` that contains all `Document` entries this patient. There may be one or multiple entries. 

The `id` we need is stored in `Bundle.entry.id` An example is displayed below:

```xml

"entry": [
        {
            "id": "5e8c7c722b730d07e5bd90c7",
```

The `id` value is used to access the `Document` record using the following interaction:

```xml
GET https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Document/5e8c7d14776a3307b2939163
```

This interaction will be used to confirm we have the correct `Document` record **before** the delete interaction is performed. Where there are multiple `Document` records to delete, eachj `id` will be needed. Where the `Bundle` contains multiple `Document` entries using `fhirpath` utility would be
a useful tool to extract all the `id` values from the `Bundle`. This can be used by saving the `Bundle` tro a JSON file and running:

```xml
fhirpath --expression 'entry.content.Bundle.entry.id' --resourceFile careplan.json
```


#### Step 3 - Identify Binaries

A care plan will contain at least one `Binary` that of the care plan itself. There may be additional attachments to the care plan, e.g a DNACPR document, which will need to be delete along with the care plan.

`Binary` entries can be found within the `Document` as `DocumentReference.location` that provides a url to the `Binary`. The example below shows this:

```xml
"location": "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5e8c7d142b730d07e5bd90ca"
```

The use of `fhirpath` can be used to identify all `Binary` locations within the `Bundle` using the following:

`fhirpath --expression 'entry.content.Bundle.entry.content.DocumentReference.location' --resourceFile careplan.json`

```xml
[
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d764b1e1d950e07f4d45603",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d77985d1d950e07f4d45609",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d84d0381d950e07f4d45669",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d88d10973854207d812481d",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d89f57573854207d8124834"
]
```

This list of all `Binary` references that are contained within the `Document`

The entry taken for `location` will be used to read the `Binary` record using the following interaction:

`https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d764b1e1d950e07f4d45603`

This interaction will be used to confirm we have the correct `Binary` record **before** the delete interaction is performed. This must be done with each `Binary`

#### Step 4 - Delete Records

At this stage, all the necessary steps have been taken to safely delete the `Patient`, `Document` and `Binary` records for the patient identified.

**Always check the `id` being used to delete the record. If in doubt, do a `read` before a `delete`

Using a `HTTP DELETE` the records can now be deleted. Any tool capable of using HTTP REST can be used to do this, with Postman being to most common. 
```xml
DELETE https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Patient/5e8c7c722b730d07e5bd90c7
DELETE https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Document/5e8c7d14776a3307b2939163
DELETE https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d764b1e1d950e07f4d45603
```

A `HTTP 204 No Content` will be returned when the record has been successfully deleted. If this is not returned, review the steps above.

Another read can be done against the deleted resource record to confirm it's been deleted. This will return a `HTTP 404 Not Found` confirming it no longer exists. 




