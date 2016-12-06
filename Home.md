## Setup

1. Unzip the archive into your artifactory /plugin/ directory.
1. Inside the /properties/ directory edit the blackduck.hub properties with:
    * Hub Url
    * Hub username
    * Hub password
    * artifactory.repos.to.search (which repos you want analyzed)
    * artifact.name.patterns.to.scan (war/zip/tar/hpi) are defaulted
1. (Optional) If you wish to change the frequency of the plugin, the groovy file has a Cron expression you can modify.
