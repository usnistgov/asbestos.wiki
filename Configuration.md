## Service Properties file

This file is located in the Asbestos War webapp.  This webapp can be found at **tomcat/Toolkits/FhirToolkit/webapps/asbestos**. Within the expanded webapp: **WEB-INF/classes/service.properties**. This file must be edited to reflect your local installation.

    # TLS XdsToolkit base path should not end with a slash
    tlsXdsToolkitBase=https://localhost:8443/xdstools
    
    # Base path should not end with a slash
    xdsToolkitBase=http://localhost:8080/xdstools
    
    # Base path should not end with a slash
    # The port number must match the bundled-tomcat application base's conf\server.xml Connector port
    fhirToolkitBase=http://localhost:9760/asbestos
   
    # Base path should not end with a slash
    hapiFhirBase=http://localhost:8080/fhir/fhir
    
    # Patient server base. This value should be updated when running the Connectathon.
    patientServerBase=http://localhost:8080/fhir/fhir
    
    # Log Capability Statement (metadata) request
    logCsMetadataRequest=false
    
    # FUTURE USE -- Empty capability statement from the HL7 FHIR site
    emptyCapabilityStatementFile=capabilitystatement/empty-capabilitystatement-base2.xml
    
    # MHD capability statement file
    mhdCapabilityStatementFile=capabilitystatement/capabilitystatement-fhirToolkitDocRecipientDocResponder.xml

## External Cache

