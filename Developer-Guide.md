## FHIR Toolkit Test Platform

### Introduction
A general introduction is found in this [link](https://github.com/usnistgov/asbestos/wiki/Introduction) and the toolkit configuration information is available [here](https://github.com/usnistgov/asbestos/wiki/Configuration).

NIST HL7 FHIR Toolkit offers a test engine that can execute HL7 FHIR TestScripts, validates FHIR resources based on a FHIR implementation guide (IG) package, and provides a platform for conformance and interoperability testing of system under test (SUT) through a collection of tests and assertions. At the time of FHIR Toolkit development, the FHIR TestScript resource was not adequate for developing a testing tool where reuse of common TestScript parts across many test collections was critical in maintaining the tests. To make this possible, resource extensions were developed. Extensions are covered in detail [here](https://github.com/usnistgov/asbestos/wiki/TestScript-Extensions). In most cases, when you see TestScript below, it refers to TestScript with extensions as developed by NIST. 

Screenshot of the FHIR Toolkit Web application home page [![Larger image](https://github.com/usnistgov/asbestos/assets/2388275/8b3d8215-74b0-4081-9008-b7ff5cef29e3)](https://github.com/usnistgov/asbestos/assets/2388275/4e165dde-18d2-4a5b-8308-c674b0393b29)

![image](https://github.com/usnistgov/asbestos/assets/2388275/cdffb68d-2b2f-4db5-a03e-f88700d78b82)



### User interface components

The main NIST FHIR Toolkit user interface components you should be aware of are TestSession, Channel, Events, and TestCollections.
Test Session - an area to work in giving isolation from other users. Similar to a Test Session in NIST XDS Toolkit. A test session in FHIR Toolkit includes channel configurations.

#### Channel 
A channel through the Proxy. FHIR Toolkit is a proxy to the SUT FHIR Base address. All traffic is routed through the Proxy which provides logs of the messages and translation. There are two kinds of channels: FHIR - data passed without modification and MHD - translation is done between MHD and XDS formats. New channel types can be added in the Java source code as an implementation of the [IBaseChannel](https://github.com/usnistgov/asbestos/blob/523a163f5941091f503f450a1ed6bb77d530eb3a/asbestos-proxy-support/src/main/java/gov/nist/asbestos/client/channel/IBaseChannel.java) Java interface.
For display purposes and by toolkit naming convention, a channel Id is prefixed with a test session if it originates from an Included test session. Channel name part without the test session prefix is displayed for channels local the current test session. For every channel interaction such as a HTTP GET or a HTTP POST, an event is created to be viewed in the channel log.

#### Events
List the events for a chosen Channel. Each message through the Proxy generates an event. Full details of an event can be displayed by selecting it.

![image](https://github.com/usnistgov/asbestos/assets/2388275/3e2e8805-25cc-4dbb-950c-e90d6b39b88e)

#### Test Collections 
All tests reside in a Test Collection. There are two types of Test Collections: client and server. Client tests are used to evaluate an SUT that initiates a transaction such as a IHE MHD IG Document Source actor. Server tests evaluate SUTs that accept transactions such as a Document Recipient actor. Each Test Collection targets a particular actor. A test collection property file (represented as a Java Properties text file format) exists to identify the type of test collection and other properties. The FhirIgName is another test collection property and this correlates to the Channel FHIR IG Version support property. Thus, when selecting a SUT channel to test, all test collections which match the same FhirIgName are displayed in the user interface.

Channel configuration as displayed in the FHIR Toolkit channel editor:

![image](https://github.com/usnistgov/asbestos/assets/2388275/1e5b2dc3-be87-4afd-b4eb-d4a68e23dee2)

Channel configuration properties text file:

![image](https://github.com/usnistgov/asbestos/assets/2388275/7ced12ec-9e1d-4aa7-99ef-ecbf06c4d5ce)

Please note, if the channel configuration FHIR IG Version Support property value is missing, all test collections are displayed by default and the channel FHIR IG validation automatically defaults to the first entry. For example, validation will be performed using MHD v3.x IG package. If a newer IG test collection or an unrelated test collection is run on MHD v3.x IG version configured channel, then it will display test failures since it validates using the default IG package. It is important to configure the channel and the TestCollection.properties file with the appropriate value. Edit FHIR Toolkit channel configuration, as shown in the screenshot above, and select the proper FHIR IG version, and this will only display test collections which target the same FHIR IG. For testing purposes, new channels for the same FHIR base address can be created with different names (you may use the Copy icon in the Edit channel configuration page) and set the IG version, this way it will not disturb the existing channel configuration and allows testing of other test collections (perhaps a newer version of IG test collection). A screenshot of TestCollection.properties is shown below.

TestCollection properties text file:

![image](https://github.com/usnistgov/asbestos/assets/2388275/65dc2f74-e18a-406b-b6f0-9eff6dda4aaa)

Add your own tests (TestScripts) to your local FhirTestCollections External Cache directory. Also, you can update the [assertions.json](https://github.com/usnistgov/asbestos/blob/523a163f5941091f503f450a1ed6bb77d530eb3a/asbestos-war/src/main/webapp/data/TestAssertions/assertions.json) file which has all the IG validation assertion references, this is useful for mapping complex assertions which are not covered through the IG validation package downloaded from the FHIR IG registry. Below is an example screenshot of a basic assertion reference displayed in NIST FHIR Toolkit. The URLs to the online-version of the IG profile are automatically built based on the assertions JSON file, but the IG requirements text excerpt is stored in the assertion file as a static reference. Typically, there is a separate test collection for each release of the IG package to isolate tests and assertion validation references.

Assertion ID reference display:

![image](https://github.com/usnistgov/asbestos/assets/2388275/0b8970f7-8a8f-451d-8ff7-00fc6739e768)

In this example, the Asbestos Assertion ID RM4_1 links to the [TestScript](https://tools.iheusa.org/script/collection/MHDv410_DocumentRecipient_minimal/test/1_Prerequisite_Single_Document_with_Binary/1_Prerequisite_Single_Document_with_Binary/RM410_RequestMessage) assertion in the TestScript.

TestScript assertion (standard TestScript feature):

![image](https://github.com/usnistgov/asbestos/assets/2388275/6a6c9754-a756-45e4-90f0-f3a32a4409f5)

### Test Definition 
[Test Definition Structure](https://github.com/usnistgov/asbestos/wiki/Test-Definition-Structure)

[Test Definition source code location](https://github.com/usnistgov/asbestos/wiki/Finding-details-in-the-sources)



### Ad-hoc TestScript Fixtures
A new FHIR Toolkit feature has been created to help test ad-hoc TestScript Fixtures, called UserSuppliedTestFixture, this is a special type of TestCollection which allows the user to submit HTTP POST requests of an ad-hoc FHIR resource bundle in a user editable text box and use the Inspector tool to perform IG package validation. (See below screenshot.) Since this is the first version the feature, IG validation requires you to manually click through links to open the submitted request and received response in the Inspector tool. The idea is to use this tool to test the response of a SUT with an editable-resource fixture and incorporate those working updates to the test fixture to be referenced by TestScript.

UserSuppliedTestFixture tool:

![image](https://github.com/usnistgov/asbestos/assets/2388275/6ba20990-4a0c-4470-99d1-58e77eecb55a)

### FHIR IG package validation
FHIR base validation feature is supported in the March 2023 Release and the following describes the internal workings of an example TestScript. In the following TestScript.xml file, source code location [src/main/webapp/data/TestCollections/MHDv410_DocumentRecipient_minimal/1_Prerequisite_Single_Document_with_Binary/TestScript.xml](https://github.com/usnistgov/asbestos/blob/523a163f5941091f503f450a1ed6bb77d530eb3a/asbestos-war/src/main/webapp/data/TestCollections/MHDv410_DocumentRecipient_minimal/1_Prerequisite_Single_Document_with_Binary/TestScript.xml). 

There are two TestScript variables declared which are specifically related to the IG package validation, internalPackageSpecificIgValidation and  channelBasedIgValidation.  The first is only used for internal validation and second is only used for the validation performed by an external FHIR base (outside of NIST FHIR Toolkit). 

The internal validation variable is coded to automatically pull the IG version from the TestCollection.properties and passes it down to the other TestScript modules imported by the main TestScript. 

The mapping of the IG version to the actual TestScription validation is defined in [src/main/webapp/data/TestCollections/Library/AggregateModule/StructureDefinitionValidation.xml](https://github.com/usnistgov/asbestos/blob/523a163f5941091f503f450a1ed6bb77d530eb3a/asbestos-war/src/main/webapp/data/TestCollections/Library/AggregateModule/StructureDefinitionValidation.xml). Notice internalPackageSpecificIgValidation is passed to the MHDPDBSuccess TestScript component call and the channelBasedIgValidation is not used at this time. This means the TestScript uses internal IG package validation not external source based channel validation. (Local IG packages are placed here in the source code: [src/main/resources/npm-fhir-ig-package](https://github.com/usnistgov/asbestos/tree/523a163f5941091f503f450a1ed6bb77d530eb3a/asbestos-war/src/main/resources/npm-fhir-ig-package).) 

To use an external validation server, you would have to pass channelBasedIgValidation as the last argument to MHDPDBSuccess  TestScript module or component call instead of the internal-variable. The default is to use the validation channel as defined in TestCollection.properties, in this case, the property is defined as FhirValidationChannelId: default__default. (In other words, the FHIR base of the "default" session and "default" FHIR channel name). A new FHIR type channel with the appropriate base address for external validation can be created and addressed in the TestCollection property file. This will go through the [ValidateFhirResourceRequest](https://github.com/usnistgov/asbestos/blob/523a163f5941091f503f450a1ed6bb77d530eb3a/asbestos-rest-services/src/main/java/gov/nist/asbestos/services/restRequests/ValidateFhirResourceRequest.java) Java class. 

### TestScript Debugger
NIST FHIR Toolkit introduced a TestScript Debugger feature to help run TestScript actions step-by-step to be able to view each step action and evaluate expressions against request and/or response in a separate pop-up style evaluation window. In other words, the feature provides an opportunity to set breakpoints, pause the TestScript execution, and run user provided FHIRPath expressions on the FHIR resources at hand. This is especially useful in debugging complex TestScript assertions written in HL7 FHIRPath language. The debugger is inactive in the normal release distribution configuration. The TestScript debugger requires a TLS connection between the FHIR Toolkit and the developer’s Web browser, additional security configuration is required on the developer machine. 

Adding TestScript breakpoints on the left column enables the Debugging feature button:

[<img src="https://github.com/usnistgov/asbestos/assets/2388275/95642521-a260-43e0-83b7-d0804b2c6bb9" width="50%" height="50%"/>](https://github.com/usnistgov/asbestos/assets/2388275/95642521-a260-43e0-83b7-d0804b2c6bb9)

Debugging the TestScript enables debugger controls (Resume, Step-over, Skip all breakpoints, Stop), runs TestScript until a breakpoint is hit, and pauses execution before the breakpoint is resumed:

[<img src="https://github.com/usnistgov/asbestos/assets/2388275/d062a860-ac7c-47bf-a651-e205fea9de63" width="50%" height="50%"/>](https://github.com/usnistgov/asbestos/assets/2388275/d062a860-ac7c-47bf-a651-e205fea9de63)

#### Resume
Resumes execution until next breakpoint is hit

#### Step-over
Steps over next debuggable-item in TestScript

#### Skip all breakpoints
Skips any remaining breakpoints and finishes run

#### Stop
Stops execution and exits debugger in the current state

Eval button is displayed for assertions:

[<img src="https://github.com/usnistgov/asbestos/assets/2388275/f060cf43-c8f7-49ad-bdff-85be90e21c61" width="50%" height="50%"/>](https://github.com/usnistgov/asbestos/assets/2388275/f060cf43-c8f7-49ad-bdff-85be90e21c61)

Opening the Eval pop-up window:

[<img src="https://github.com/usnistgov/asbestos/assets/2388275/1c248870-8e5d-49f0-a929-7406ff0cae87" width="50%" height="50%"/>](https://github.com/usnistgov/asbestos/assets/2388275/1c248870-8e5d-49f0-a929-7406ff0cae87)

Assertion FHIRPath Expression Editor:

[<img src="https://github.com/usnistgov/asbestos/assets/2388275/2f163f28-a0d9-455a-a0f5-1f6161123f99" width="50%" height="50%"/>](https://github.com/usnistgov/asbestos/assets/2388275/2f163f28-a0d9-455a-a0f5-1f6161123f99)

### Example Test Collection page view
[<img src="https://github.com/usnistgov/asbestos/assets/2388275/9c33e744-bdcb-4e4e-ae7d-152b4fbae829" width="50%" height="50%"/>](https://github.com/usnistgov/asbestos/assets/2388275/9c33e744-bdcb-4e4e-ae7d-152b4fbae829)


### Online copy of the FHIR Toolkit
A copy of the NIST FHIR Toolkit Web application is hosted by IHE USA [FHIR Toolkit (iheusa.org)](https://tools.iheusa.org/script/collection/MHDv410_DocumentRecipient_minimal/test/1_Prerequisite_Single_Document_with_Binary/1_Prerequisite_Single_Document_with_Binary). (This website availability is controlled by an external host, outside of NIST, and is not guaranteed to be always accessible.)

