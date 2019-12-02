NIST FHIR(R) Toolkit
December 2019 Release (version 1.0)

## Requirements
The instructions assume your system is capable of running Apache Tomcat Server Version 9.0.26. This means Java 8 should already be installed and accessible through your system environment. It also assumes the following system ports:<br />
9705 Tomcat Shutdown port<br />
9709 AJP<br />
9743 TLS (reserved for future)<br />
9760 HTTP<br />
are all available and free to be used by the FHIR Toolkit's Tomcat CATALINA_BASE. The CATALINA_BASE environment variable specifies location of the root directory of the "active configuration" of Tomcat. See <installation-directory>/tomcat/RUNNING.txt for more details on CATALINA_BASE. Each type of Toolkit (FHIR, XDS) makes use of a dedicated CATALINA_BASE.

## Background on Tomcat/Catalina_Base
Most users of Tomcat are familiar with the sub-directories within Tomcat: bin, conf, logs, temp, webapps etc. The scripts in bin are used to start/stop Tomcat.  FHIR Toolkit uses a more advanced configuration of Tomcat where there are multiple Catalina_Bases - independent areas of Tomcat that can be started/stopped independently.  They share common bin logs, temp directories and 

How to Setup\Install
Unzip the contents to a folder of your choice. The full path of this folder will be referred to as "<installation-directory>". In the examples below, you will have to replace the <installation-directory> token with the directory location of the folder where the zip file was extracted.

Contents
The zip file contains a Tomcat Application Server bundled with the FHIR Toolkit web application. It is configured to run on HTTP port 9760.

NOTE: The zip file does NOT include XDS Toolkit or the HL7 HAPI FHIR distributions.
For information on installing them if you do not already have them on your system, please see below:

 General XDS Toolkit Installation instructions can be found at: https://github.com/usnistgov/iheos-toolkit2/wiki/installing
 The following instructions demonstrate how to install an XDS Toolkit release in to the provided Toolkit Catalina base shell. A Catalina base shell is only the configuration to start Tomcat but without the XDS Toolkit Java Web Application Archive (WAR) file.
 The XDS Toolkit Catalina base shell is located in the <installation-directory>/tomcat/Toolkits/XdsToolkit folder.
     Download an XDS Toolkit release (WAR file) from the Releases Page: https://github.com/usnistgov/iheos-toolkit2/releases
     Rename the downloaded war file to "xdstools.war". This will simplify the web application context reference.
     Place the downloaded xdstools.war into the <installation-directory>/tomcat/Toolkits/XdsToolkit/webapps folder
     Start Tomcat for XdsToolkit

     On Windows
     REM Set CATALINA_HOME to the Tomcat directory
     SET CATALINA_HOME=<installation-directory>\tomcat
     REM Set the XDS Toolkit Catalina Base
     SET CATALINA_BASE=%CATALINA_HOME%\Toolkits\XdsToolkit

     REM Start Tomcat
     %CATALINA_HOME%\bin\startup.bat

     REM Uncomment the following to shutdown Tomcat
     REM %CATALINA_HOME%\bin\shutdown.bat

     On *nix
     # Set CATALINA_HOME to the Tomcat directory
     export CATALINA_HOME=<installation-directory>/tomcat
     # Set the XDS Toolkit Catalina Base
     export CATALINA_BASE=$CATALINA_HOME/Toolkits/XdsToolkit

     # Start Tomcat
     $CATALINA_HOME/bin/startup.sh

     # Uncomment the following to shutdown Tomcat
     # $CATALINA_HOME/bin/shutdown.sh

     If there are any port conflicts, check to see if these ports are free and available to be used by XDS Toolkit:
     9775 Tomcat Shutdown port
     9779 AJP
     9773 TLS
     9770 HTTP
     7297 Proxy Port
     5000-5015 PIF Listener port range

     Open a web browser to http://localhost:9770/xdstools and dismiss any alerts or pop-ups related to External Cache.
