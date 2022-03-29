:toc:

== Overview

The toolkit download is a zip file named asbestos.version.zip.  It contains a full installation of Tomcat
pre-loaded with the toolkit components.  The components are

* FHIR Toolkit (proxy, test engine, and UI)
* XDS Toolkit (needed for testing MHD XDSonFHIR option)
* HAPI FHIR JPA Server v5.4.0

While there is one Tomcat Home there are several Tomcat Bases (independent instances of Tomcat). The overall contents look like:

    asbestos/
       tomcat/
          bin/
              start.sh            Starts entire tool
              start.bat
              stop.sh             Shuts down entire tool
              stop.bat
          HapiFhir/
                   base           The HAPI FHIR JPA Starter Web Application base
          Toolkits/
              ExternalCache/      External Cache shared between XDS Toolkit and FHIR Toolkit
                                  All internal tools auto-configure to use it
              FhirToolkit/
                  conf/
                      service.properties   Controlling properties file for server
                  webapps/
                      asbestos    FHIR Toolkit WAR
                      ROOT/
                          serviceProperties.json   Secondary properties file for UI
              XdsToolkit/
                  webapps/
                       xdstools/  XDS Toolkit


== System Requirements
At least Java 8 should be installed and accessible through your system shell environment or command prompt. The system should also meet requirements to run Apache Tomcat Server Version 9.0.26. At least one of these environment variables is needed to run this program: `JAVA_HOME` or `JRE_HOME`. The following system ports should be available and free to use:

=== NIST FHIR Toolkit Ports
|===
| Port | Used by
|9705| Tomcat Shutdown port
|9709| AJP
|9743| TLS (reserved for future use)
|9760| HTTP
|===

=== XDS Toolkit Ports
|===
| Port | Used by
| 5000-5035 | PIF Listener port range
| 8297 | Proxy Port
|9770 | HTTP
|9773 | TLS
|9775 | Tomcat Shutdown port
|9779 | AJP
|===

=== HAPI FHIR JPA Server
|===
| Port | Used by
|7705| Tomcat Shutdown port
|7080| HTTP
|7081| TLS
|===

== Terms
|===
|Term | Description
|CATALINA_HOME | The Tomcat installation directory.
|CATALINA_BASE | The CATALINA_BASE environment variable specifies location of the root directory of the "active configuration" of Tomcat. See `tomcat/RUNNING.txt` for more details on CATALINA_BASE. Each type of Toolkit (FHIR, XDS) makes use of a dedicated CATALINA_BASE.
|FHIR Toolkit| NIST FHIR Toolkit is used for the IHE MHD profiles and FHIR testing.
|XDS Toolkit| NIST XDS Toolkit is used for the IHE XDS profiles.
|===

== Contents
The `asbestos.zip` file contains a Tomcat Application Server bundled with the following Java Web
Applications:
* FHIR Toolkit v2.2.y (uses HL7 FHIR v4 Resources)
* XDS Toolkit v7.7.+
* HAPI FHIR v5.4.0 

Of these elements, XDS Toolkit is optional.  It is only required if the IHE MHD (XDSonFHIR) options are used for testing. In the future its
installation will be optional.

== Installation
Unzip the contents to a directory of your choice. The full path of the directory to which the ZIP file was
extracted will be referred to as `<installation-directory>`.
In the references below, you will have to replace <installation-directory> with the directory location of the
folder where the ZIP file was extracted.

== Configuration

See https://github.com/usnistgov/asbestos/wiki/Configuration.

== Starting FHIR Toolkit

=== Starting FHIR Toolkit the easy way

We have installed two custom scripts in `tomcat/bin`. The scripts will start HAPI FHIR, XDS Toolkit, and FHIR
Toolkit (in that order).

==== On *nix

|===
|Script  |
|`start.sh [jre1.8]` | To start the HapiFhir, XDSToolkit base, and the FhirToolkit base (in that order). If you are using Java 8, you must supply the additional parameter `jre1.8` to `start.sh`. Java 9 or above does not require the additional start script parameter.
|`stop.sh`  | to stop all components
|===

=== On Windows 10

|===
|Batch file  | |
|`start.bat [jre1.8]` | To start the HapiFhir, XDSToolkit base, and the FhirToolkit base (in that order). **Note:** `start.bat`
must be typed along with the `.bat` file extension. If you are using Java 8, you must supply the additional parameter `jre1.8` to start.bat. Java 9 or above does not require the additional start script parameter.|
|`stop.bat`  | To stop all components |
|===

=== Launching FHIR Toolkit UI
To launch the UI for FHIR Toolkit, open a Web browser to http://localhost:9760/

==== Setup
Once FHIR Toolkit is open, navigate to the Setup page and run the necessary tests according to the instructions on the Setup page.

== Advanced installation options

In the above default configuration, FHIR Toolkit, HAPI, XDS Toolkit and the user's browser are all running on one
machine
and all references between system components are through localhost. FHIR Toolkit can be installed and configured with
all the Tomcat services in different instances of Tomcat on different machines and the UI running through a
real hostname.

There are currently two sources for configuration information: the HOW-TO section below and
https://github.com/usnistgov/asbestos/wiki/Configuration.  These will be combined in the future.

== HL7 HAPI FHIR

https://hapifhir.io/

== The version of the HAPI FHIR that was used to test FHIR Toolkit can be found here
* https://github.com/hapifhir/hapi-fhir-jpaserver-starter/releases
* You may need to update the FHIR Toolkit service.properties file to reflect the FHIR Base URL that is in use.

== The Default External Cache Location
The default ExternalCache location for all Toolkits is `<installation-directory>/tomcat/Toolkits/ExternalCache`



HL7(R), HEALTH LEVEL SEVEN(R), FHIR(R) and the FHIR Logo (R) are trademarks owned by Health Level Seven International, registered with the United States Patent and Trademark Office.

Sun, the Sun logo, Sun Microsystems, Solaris, HotJava, and Java are trademarks or registered trademarks of Sun Microsystems, Inc. in the U.S. and certain other countries.
