# Home Automation - ESPHome - HydroQC

This page is intended specifically for users of Home Automation with the [HydroQC](https://hydroqc.ca/en/) add-on.

## Prepare Home Assistant First

It is assumed your Home Assistant is using SQLite. If you have another database, these queries may work but have not been tested on any other database except SQLite. SQLite is the default database that is installed from the Home Assistant image available via Raspberry Pi Imager.

Install the SQLite Web app (formerly known as add-on) into Home Assistant. More info [here](https://github.com/hassio-addons/app-sqlite-web/blob/main/README.md). Ensure you add it to your sidebar.

Install the SQL Integration into Home Assistant. Instructions can be found [here](https://www.home-assistant.io/integrations/sql).

Before using these queries, you will need to modify Home Assistant configuration.yaml to extend sensor history to 60 days. Without this modification, the queries may not identify previous critical events days when calculating averages. Add this code block to your HA configuration.yaml


    recorder:  
        purge_keep_days: 60


## Interactively Fetching HQ Hourly Consumption History

1. The first query is called [Get HQ hours](https://github.com/illigtr/hydroqc/blob/main/SQLite%20-%20Get%20HQ%20Hours.txt).
2. Download and save the query.
3. Select SQLite Web from your sidebar. 
4. Find the query box.
5. Copy the downloaded query into the box and click Execute.
6. Your hourly consumption should be neatly formatted in rows for dates, and columns for 24 hours.
7. Click on Export CSV in SQLite to download the formatted data for Excel.

## Creating SQL Sensors for Averages

