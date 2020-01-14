# Validating a Capability Statement Resource at Connectathon

## Validating elements
Use the tables to see if the Capability Statement resource in question has the following elements.

[Capability Statement Reference](https://www.hl7.org/fhir/capabilitystatement.html)

| [CapabilityStatement.status](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.status) ||
|--|--|
| Cardinality | 1..1 |
|Type| code|
|Expected value| active|


|[CapabilityStatement.experimental](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.experimental)||
|--|--|
|Cardinality| 0..1|
|Type| boolean|
|Expected value| If present, value should be 'false'.|

|[CapabilityStatement.kind](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.kind)||
|--|--|
|Cardinality| 1..1|
|Type| code|
|Expected value| `instance` or `capability`. We do not expect a `requirements` capability statement at Connectathon.[Details](#ImplementationOrCapability)|


|[CapabilityStatement.software](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.software)||
|--|--|
|Cardinality| 0..1 [Software](#Software) <br> If present, one of these element(s) are required: <br>  `CapabilityStatement.software.name` <br>   Optional: <br> `CapabilityStatement.software.version`|


|[CapabilityStatement.implementation](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.implementation)||
|--|--|
|Cardinality| 0..1 [Implementation](#Implementation) |

|[CapabilityStatement.implementation.description](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.implementation.description)||
|--|--|
|Cardinality| 1..1|

|[CapabilityStatement.implementation.url](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.implementation.url)||
|--|--|
|Cardinality| 0..1|


 <a name='ImplementationOrCapability'>* Implementation or Software is required for Connectathon</a>

| Implementation Element is Present | Software Element is Present  | |
|---|---|---|
|<a name='Implementation'></a> T | T or F | (`CapabilityStatement.kind`=`instance`) <br>[CapabilityStatement.rest](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.rest):<br>Expected `CapabilityStatement.rest.mode` = `server`<br>or<br>Expected `CapabilityStatement.rest.mode` = `client`<br>"Multiple repetitions allow definition of both client and/or server behaviors or possibly behaviors under different configuration settings (for software or requirements statements)."|                              
|<a name='Software'></a> F | T | (Kind=Capability) "Because it is not dependent on any particular implementation, the profile cannot provide specific details such as endpoint addresses. It may also need to document various configurations in which the application can be set up or describe the degree of customizability associated with the solution."<br>Expected CapabilityStatement.rest.mode = CLIENT |   
| F | F | Requirements capability statement not expected at Connectathon. |   


|[CapabilityStatement.fhirVersion](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.fhirVersion)||
|--|--|
|Cardinality| 1..1|
|Type| code|
|Expected value|4.0.0 FHIR Release 4 (Normative + STU).<br>or<br>4.0.1 FHIR Release 4 Technical Correction.|


|[CapabilityStatement.format](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.format)||
|--|--|
|Cardinality| 1..*|
|Terminology Binding| [MimeType](https://www.hl7.org/fhir/valueset-mimetypes.html)|
|Type| code|
|Expected value(s)|  application/fhir+xml, application/fhir+json|


|[CapabilityStatement.rest](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.rest)||
|--|--|
|Cardinality| 0..*  |
|Expected element count| At least one.|


|[CapabilityStatement.rest.mode](https://www.hl7.org/fhir/capabilitystatement-definitions.html#CapabilityStatement.rest.mode)||
|--|--|
|Cardinality| 1..1  |
|Expected value| client or server|
                                        

## Actor specific REST elements:
[Examples from IHE FTP Site](ftp://ftp.ihe.net/TF_Implementation_Material/fhir/CapabilityStatement/)

[Document Consumer](ftp://ftp.ihe.net/TF_Implementation_Material/fhir/CapabilityStatement/capabilitystatement-IHE_MHD_DocumentConsumer.xml)

[Document Recipient](ftp://ftp.ihe.net/TF_Implementation_Material/fhir/CapabilityStatement/capabilitystatement-IHE_MHD_DocumentRecipient.xml)

[Document Responder](ftp://ftp.ihe.net/TF_Implementation_Material/fhir/CapabilityStatement/capabilitystatement-IHE_MHD_DocumentResponder.xml)

[Document Source](ftp://ftp.ihe.net/TF_Implementation_Material/fhir/CapabilityStatement/capabilitystatement-IHE_MHD_DocumentSource.xml)

                                        
## Getting a SERVER Capability Statement - GET Metadata
`GET [base]/metadata{?mode=[mode]} {&_format=[mime-type]}`   

### Mode parameter

|[Mode parameter](https://www.hl7.org/fhir/http.html#capabilities)||
|--|--|
|full (or mode not present)|	A Capability Statement that specifies which resource types and interactions are supported|
|normative|	As above, but only the normative portions of the Capability Statement|
|terminology|	A TerminologyCapabilities resource that provides further information about terminologies which are supported by the server|

### Format parameter

In order to support various implementation limitations, servers SHOULD support the optional _format parameter to specify alternative response formats by their MIME-types.
Reference: https://www.hl7.org/fhir/http.html#parameters

### Use the FHIR Toolkit GET Tool
In FHIR Toolkit, click on the GET Tool link and enter an URL for the metadata resource.

### Use curl to get the metadata
`curl -O -H "Accept:application/json+fhir" --url [base]/metadata`

#### CURL Example
`curl -O -H "Accept:application/json+fhir" --url http://localhost:8081/asbestos/proxy/default__limited/metadata`

## FHIR Validator
[FHIR Validator](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator)

### Download the org.hl7.fhir.validator.jar validator 
[Download FHIR Validator](https://fhir.github.io/latest-ig-publisher/org.hl7.fhir.validator.jar)
File size: 57,424,643 bytes

### Running the org.hl7.fhir.validator.jar validator

#### Example based on a Capability Statement resource URL
`java -jar org.hl7.fhir.validator.jar http://localhost:8081/asbestos/proxy/default__limited/metadata -version 4.0.0 -profile http://hl7.org/fhir/StructureDefinition/CapabilityStatement`

#### Example based on a Capability Statement XML resource file
`java -jar org.hl7.fhir.validator.jar xdsChannelCapabilityStatement.xml -version 4.0.0 -profile http://hl7.org/fhir/StructureDefinition/CapabilityStatement`

#### Sample output

```FHIR Validation tool Version 4.1.42-SNAPSHOT (Git# aabe8b43eba2). Built 2020-01-11T06:40:02.285+11:00 (4 days old)
Detected Java version: 1.8.0_221 from C:\Users\_\jre on amd64 (64bit). 3596MB available
Arguments: xdsChannelCapabilityStatement.xml -version 4.0.0 -profile http://hl7.org/fhir/StructureDefinition/CapabilityStatement
Directories: Current = C:\Users\_, Package Cache = C:\Users\_\.fhir\packages
  .. FHIR Version 4.0, definitions from hl7.fhir.r4.core#4.0.1
  .. connect to tx server @ http://tx.fhir.org
    (v4.0.1)
  .. validate [C:\Users\_\xdsChannelCapabilityStatement.xml] against [http://hl7.org/fhir/StructureDefinition/CapabilityStatement]
Success...validating C:\Users\_\xdsChannelCapabilityStatement.xml:  error:0 warn:0 info:0
```
