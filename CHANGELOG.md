#### Version 1.2.0
* Fix the report settings and panel list to open as dropdown menus
* Fix unreadable labels and clipped cards in grouped report summaries
* Fix heading sizes and spacing in reports so long titles wrap beside the panel options
* Fix to increase the default time limit for report generation from 5 to 30 minutes

#### Version 1.1.0
* Add module settings for GeoIP2 Country, City and ASN databases
* Add a link from reports to the website's access-log search
* Fix to use `/var/tmp` to reduce memory use during report generation
* Fix to keep reports working when local referrers exceed GoAccess's filter limit
* Fix to hide local referrers by default while preserving traffic statistics
* Fix vertical report layouts to fill the available width
* Fix report padding, header alignment, pagination and corner styles to follow the active theme
* Fix report theme synchronization when stylesheets load, change or are removed
* Fix report sandbox bypass during in-page navigation
* Fix report worker isolation and user and group checks
* Fix worker startup warnings and scheduled report error output

#### Version 1.0.1
* Add GoAccess reports for Apache and Nginx websites as a Virtualmin feature
* Add hourly, daily or manual report updates
* Add settings for log format, days to include, entries per panel, rotated logs, anonymized IPs, query strings and crawlers
* Add HTML report downloads
* Add a report list with each domain's schedule, last update, requests and status
* Add domain owner access with permissions for updating reports and changing settings
* Add module config options for the GoAccess path, time limit, log file limit and default schedule
* Add report generation as the domain owner with a time limit, keeping the last good report if an update fails
* Add report backup and restore, paused updates while a server is disabled, and cleanup when the feature is removed
* Add virtual server validation checks for the GoAccess install, settings and scheduled job
* Add Webmin Actions Log entries for report updates and settings changes
