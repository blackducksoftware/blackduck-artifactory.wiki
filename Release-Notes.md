# 1.2.0
* Added a new REST API call to enable the testing of multiple elements of the Hub Artifactory configuration.
* Added a new REST API call to clear the REST and CLI log files.
* Added a new parameter to the groovy file which allows you to set a scanning cut-off date.

# 1.1.0
* Eliminated the Properties file by moving all Properties file functionality into the groovy file.
* The default behavior of scanning is now dryRun=false. This parameter does not push the scan
results to the Hub until the value is changed to true.
* A new log file is added which captures the date/time stamps of all automated scans (CRON jobs).

# 1.0.0
* Initial Release