Like XDS Toolkit, FHIR Toolkit uses an External Cache to manage local data. The External Cache is a local directory that is readable/writable by the user account that FHIR Toolkit/Tomcat runs in. All local data is written here.

While it is shared with XDS Toolkit, there are no sections (sub directories) of the External Cache that are written by both tools.

## Sections used by FHIR Toolkit

**FhirChannels** - configuration and logs for the Proxy Channels.

    FhirChannels/
        testSession1/
        testSession2/
             channel1/
             channel2/
                 config.json  -- channel configuration
                 fhir/   -- each directory here is a resource type
                     Bundle/    -- all transactions land here
                         2019_10_31_13_42_12_604/
                         2019_10_31_13_18_49_791/   -- single event
                             task0/   --  client side
                                 request, response, details.
                             task1/   --  server side
                             task2/   -- secondary server side - like GET Patient
                     DocumentReference/
                     Patient/

**FhirTestAssertions**

**FhirTestCollections**

**FhirTestLogs**

**FhirTestCollections.lock**



