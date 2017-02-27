## Official Documentation
[Hub Artifactory plugin version 2.0.2](https://github.com/blackducksoftware/hubintegrations-all/blob/master/Hub_Artifactory_Plugin_v.2.0.2.pdf)

## Setup

To install the Hub Artifactory plugin:

1. SSH to the server hosting your Artifactory instance.

1. Navigate to the location where you saved the Hub Artifactory zip file.

1. Unzip and extract the zip file to a directory on the machine hosting your Artifactory installation. The
structure of the .zip file is:

/

-blackDuckScanForHub.groovy

-lib

/

-jarFile.jar

-jarFile2.jar


4. Place the blackDuckScanForHub.groovy file in:

.../path/to/your/artifactory/etc/plugins/.

5. Create a lib folder in: .../path/to/your/artifactory/etc/plugins/, so that the path to
the lib folder is: .../path/to/your/artifactory/etc/plugins/lib.

6. There are approximately 12 .jar files contained within the .zip file. Place all .jar files from the
.zip file in the lib folder you created in the previous step.

7. Schedule the scans of your Artifactory repositories by configuring the CRON job in the
blackDuckScanForHub.groovy file. This is discussed in Configuring the Scanning Schedule on
page 8 of the PDF documentation.

8. Restart Artifactory using the commands:

l service artifactory stop

l service artifactory start



## Troubleshooting

If nothing appears to be happening please modify Artifactory's plugin logging level.

### Controlling Plugin Log Level

The default log level for user plugins is "warn". To change a plugin log level, add the following to 

${ARTIFACTORY_HOME}/etc/logback.xml:

```
<logger name="com.blackducksoftware.integration.hub.artifactory.scan.blackDuckScanForHub">
  <level value="info"/>
</logger>
```

The plugin also exposes a testing REST endpoint. If your Artifactory server is available at http://ARTIFACTORY_SERVER and you have administrator credentials 'admin/password', you can try:
```
curl -X GET -u admin:password "http://ARTIFACTORY_SERVER/artifactory/api/plugins/execute/testConfig"
```

If the plugin is configured correctly, you should get a response like this if everything is working as intended:

```
canConnectToHub: OK
artifactsFound: 1
loggedCronRuns:
addPolicyStatus 2017-01-03T14:14:00.004
addProjectVersionUrl 2017-01-03T14:15:00.002
scanForHub 2017-01-03T14:15:00.002
```

Your response might be a little different, but the essential pieces are getting 'OK' for canConnectToHub and getting a number greater than zero for artifactsFound.