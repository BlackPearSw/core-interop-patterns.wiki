# pyrusCloud API - Retrieve a Core Care Plan

## Overview

Knowing that pyrusCloud has a care plan for a patient, may not be enough for some use cases. The pyrusCloud API is able to use the information returned by a patient care plan search to retrieve a care plan either as structured data or 
being able to extract the encoded PDF copy.

### Prerequisites

A Warden service user account with the following permissions:

- search:Patient
- Search:Document
- Read:Binary

Warden accounts are created by Black Pear upon request.

**FHIRPath**

The opensource tool FHIRPath is used to extract further data from the returned results. This tool can be used via a web interface or as a command line interface. The tool is available here <a href="https://github.com/HL7/fhirpath.js">FHIRPath</a>


Following on from the curl search, if you get an exact patient match, the ocal Patient identifier must be obtained by using FHIRPath:

`fhirpath entry.first().id`

This can be performed using either the command line or using a web interface. The command line syntax is as follows:


`fhirpath --expression 'entry.first().id' --resourceFile patient.json`

This will return the local id for the patient record:

```text
[
 "5d7648b51d950e07f4d45600"
]
```

This identiifer can be used to search for related documents stored in pyrusCloud.

**Search for documents related to patient**

Using the patient local id extracted using fhirpath, we can search for any related documents.

```text
curl -X GET \

'https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Document?subject:Patient=5d7648b51d950e07f4d45600' \
-H 'Accept: */*' \   -H 'Accept-Encoding: gzip, deflate' \
-H 'Accept-Encoding: gzip, deflate' \
-H 'Authorization: Basic ADD_BASIC_CREDENTIALS IN BASE64'
```

This returns a Bundle of matching Document resources. A Document resource is also a Bundle! Note that the result is paged, so you may need to pull additional result pages.

To find the referenced files (including the PDF documents) use:

```text
fhirpath entry.content.Bundle.entry.content.DocumentReference
```

The command line syntax is as follows:

```text
fhirpath --expression 'entry.content.Bundle.entry.content.DocumentReference' --resourceFile careplan.json
```

To find the urls of referenced files use:

`fhirpath entry.content.Bundle.entry.content.DocumentReference.location`

The care plan contains several DocumentReference resources, which point to a Binary resource that contains the Base64 encoded PDF document.


`fhirpath --expression 'entry.content.Bundle.entry.content.DocumentReference.location' --resourceFile careplan.json`

The outpout from this is displayed below:

```json
[
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d764b1e1d950e07f4d45603",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d77985d1d950e07f4d45609",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d84d0381d950e07f4d45669",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d88d10973854207d812481d",
  "https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d89f57573854207d8124834"
]
```

It is possible to use these references to locate the exact binary resource.

**Retrieve Document**

To read resource from location the binary id is used. In this example the id https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d764b1e1d950e07f4d45603 will be used.

```text
curl -X GET \

‘https://endor.blackpear.com/pyruscloud/v1/esp/fhir/Binary/5d764b1e1d950e07f4d45603’ \
-H 'Accept: */*' \
-H 'Accept-Encoding: gzip, deflate' \
-H 'Authorization: Basic ADD_BASIC_CREDENTIALS IN BASE64'
```

This returns a Binary resource with b64 encoded content of type contentType

```json
{
  "resourceType": "Binary",
  "text": {
    "status": "generated",
    "div": "<div xmlns=\\\"http://www.w3.org/1999/xhtml\\\"><h2>Electronic Palliative Care Co-ordination System Record</h2><h3><i>Subject: </i>Mrs Theresa Test Trafford<br /><i>Born: </i>12-December-1928<br /><i>NHS: </i>390 535 5604</h3></div>"
  },
  "contentType": "application/pdf",
  "content": “Base64 encoded content”
}
```

The Content is the PDF that is base64 encoded. Once decoded, this will be the PDF version of the care plan. A Base64 to PDF decoder (Base64 Guru) was used to convert the binary content back into a PDF document.
