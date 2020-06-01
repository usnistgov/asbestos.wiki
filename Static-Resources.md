# How does Resource static load work?

Toolkit manages some frequently references resources in the default FHIR server (usually the local installation of HAPI). 
From this comes two issues: why bother with static loading and how does it work?

## Why?

In TestScript the defined way to work with support resources is to install them in a server during setup, possibly using the autocreate 
feature. This has a number of problems.  First it creates a lot of extra transactions to a server that have nothing to do with 
the testing at hand.  

Next is the problem of server management and selection. The first focus of this toolkit is the testing of MHD and it is not
necessary for the MHD server to also host Patient resources.  Many environments for MHD will have a separate hosting of
Patients and the users need this flexibility. There is a facility documented in TestScript to 
refer to multiple servers but it requires they be coded into the TestScript which does not fit into our tooling 
architecture. 

The third issue relates to the lifetime of a test. It is clear from the definitions in TestScript and TestReport, as well
as the supplemental documentation such as testing.html, that there is no intended residual footprint of a test beyond the creation
of a TestReport. TestScript allows the test writer to cleanup any residual in the server being tested using the teardown
phase of TestScript. This does not accomodate the style of testing used in this toolkit. Instead of zero residual in the server
we depend on a residual to allow the user to debug the server (or client) using this tool. From  previous work we have found
that auto-deletion makes this more difficult. A key piece of this is the FHIR Toolkit Inspector, a visualizatino tool
that can focus on a test definition or on the contents of the server, linked or not linked to a test.

The fourth issue relates to the management of Patient and similar resources.  For a testing event the event staff create
reference server(s) to host a Patient collection that testers may or shall use. In this case that server is not writable by
the user of this toolkit.

In this project static loading is used for support resources like Patient.  The testing is not
focused on the Patient resource but the resources that are the focus must reference a Patient resource in a running server.

## How does it work?

This discussion will focus on Patient resources. In the future this will be expanded to other resource types but 
the principles and operation are the same.

Toolkit comes with an internal HAPI server which is used in a support capacity.  One use is to hold the Patient resource.
A documented setup operation for toolkit is to install the collection of Patients. This is a locally perfomed operation
since it is not mandatory that the supplied HAPI server be used.  It is just the default and many users use their own
servers.

This setup process installs the Patient resources in the support server. This is done by a supplied TestScript. This
script  relies on a TestScript extension supported by the toolkit's test engine (TestScript language interpreter) that allows
conditional operations.  This means a TestScript Operation can be part of a if-then logic sequence.  The if-part queries
the support server to see if the Patient exists.  It is only loaded if necessary. This avoids duplicate entries.

As part of Patient resource installation, a Patient cache is created within toolkit.  This is located at

    EC/FhirTestLogs/default__default/cache/
    
This path deserves some explanation.  EC stands for External Cache, a support directory used to store local data.  It is
database for toolkit.  default__default refers to the default channel (second default) of the default test session (first
default). Channels are connections to servers and test sessions can be used as user accounts although they have other uses
as well.

This cache directory holds a search result Bundle named for each Patient in the managed collection. Each Bundle contains
a single Patient resource along with its fullURL.

This cache is referenced by convention from the TestScript.  Toolkit's test engine implements this convention. To understand 
this convention it is necessary to understand the structure of a test definition in this tool.

A test definition is a directory: 

    EC/FhirTestCollections/<testCollectionName>/<testName>
    
where <testCollectionName> is the name of a test collection (our tests are always part of a collection) and where
<testName> is a test in that collection.  This test directory has a fixed format. In the context of this tool, a test
definition is this directory or directory format.

A test definition has a TestScript.xml file. Note that in all our discussions xml and json are interchangeable so this
could of been TestScript.json. That script may have references to static fixtures referenced by

    <resource>
      <reference value="<resourceType>/<resourceName>"/>
    </resoruce>
    
Here <resourceType> is a valid FHIR Resource type, like Patient.  <resourceName> is just a name/id. This reference must
be backed by content in the test definition.  An example from one of our tests:

    <fixture id="thePatient">
        <autocreate value="false"/>
        <autodelete value="false"/>
        <resource>
            <reference value="Patient/Alex_Alder"/>
        </resource>
    </fixture>
    
And the supporting test definition structure is:

    <testName>/
      TestScript.xml
      Patient/
        Alex_Alder.xml
        
The Patient directory holds all static Patient resources in the test defintion.  Alex_Alder.xml is a valid XML
representation of a Patient resource.

Back to the discussion of static loading...

Static Patients, that is Patient resources defined in the test definition, are handled in a special way. Static Patients 
are assumed to be links to actual cached Patients. The test writer knows the static Patients that are defined in toolkit. The link between this static definition and the Patient cache is
the name of the Patient resource file, Alex_Alder.xml.  A file must exist in the Patient cache by the same name.
This name is created in the Patient cache by combining the Patient.given and Patient.family.

## How does the cache get built?

Again this focuses on Patient since that is the only cached resource type at the moment. This relies on the test collection
Test_Patients. There is a special entry on the Setup page of the UI linking to this collection. Test collections reside
in 

    EC/FhirTestCollections/<testCollectionName>
    
Each collection has an option property file named TestCollection.properties.  If this file is missing the default properties 
are assumed:

    TestType: server
    
indicating this test collection contains server tests. An optional property is present for to-be-cached resources:

    cache: true
    
This property setting forces a single change to the operation of the test engine when processing this collection.
First, there is a common TestScript.xml file for the collection instead of the normal, one per test, approach. This TestScript
is used to load all patients in the collection, run one at a time.  The test script is run once per test and each test
contains the contents of one cache-able entry.  For example:

    Chip_Carr/
      Patient/
        patient.xml
        
The patient resource contained in patient.xml or course resides in a directory named Patient like it would in any other
test collection.  The filename (patient.xml) is not important other than it must end with .xml or .json.

The actual logic for sensing, loading, caching of the Patient resource is contained in TestScript.xml. The rough logic is:

* Search for Patient on the current channel using parameters for given name, family name, and date of birth.
* If found, store the resource in the cache.
* If not, write the Patient resource to the server and find it with the same search and store in the cache.

The operation to store a resource in the cache is a custom operation defined by this implementation of TestScript (our 
test engine). The file name in the cache is:

    cache/
      Patient/
        ${givenName}_${familyName}.json
        
This naming convention is mirrored in the referencing TestScript (actual tests) as:

    <fixture id="thePatient">
        <autocreate value="false"/>
        <autodelete value="false"/>
        <resource>
            <reference value="Patient/Alex_Alder"/>
        </resource>
    </fixture>

as discussed above. The reference value is the link.

The benefit of defining this procedure in TestScript is that the result of intermediate steps and checks are displayable
in the tool UI.  Early implmentations relied on a Java implementation in the test engine which hid these steps.  We tested
a FHIR server that incorrectly reported SEARCH-SET and the vendor/implementer could not diagnose the problem without our help. 

Note about Patients managed by toolkit.  These Patient resources must contain given and family names and a dob to be used.
All other attributes are ignored in the search for loading the cache although they can contain any attributes deemed necessary
for testing.


