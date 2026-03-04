# Home Automation - ESPHome - HydroQC

This page is intended specifically for users of Home Automation with the [HydroQC](https://hydroqc.ca/en/) add-on.

## Prepare Home Assistant First

1. It is assumed your Home Assistant is using SQLite. If you have another database, these queries may work but have not been tested on any other database except SQLite. SQLite is the default database that is installed from the Home Assistant image available via Raspberry Pi Imager.

2. Install the SQLite Web app (formerly known as add-on) into Home Assistant. More info [here](https://github.com/hassio-addons/app-sqlite-web/blob/main/README.md). Ensure you add it to your sidebar.

3. Install the SQL Integration into Home Assistant. Instructions can be found [here](https://www.home-assistant.io/integrations/sql).

4. Before using these queries, you will need to modify Home Assistant configuration.yaml to extend sensor history to 60 days. Without this modification, the queries may not identify previous critical events days when calculating averages. Add this code block to your HA configuration.yaml

```yaml
    recorder:  
        purge_keep_days: 60
```

## Interactively Fetching HQ Hourly Consumption History

1. The first query is called [Get HQ hours](https://github.com/illigtr/hydroqc/blob/main/SQLite%20-%20Get%20HQ%20Hours.txt).
2. Download and save, or copy/paste, the query.
3. Select SQLite Web from your sidebar. 
4. Find the query box.
5. Copy the downloaded query into the box and click Execute.
6. Your hourly consumption should be neatly formatted in rows for dates, and columns for 24 hours.
7. Click on Export CSV in SQLite to download the formatted data for Excel.

## Creating SQL Sensors for Averages

1. Ensure you have installed the official SQL integration into Home Assistant.
2. Three queries have been prepared to create the following:
    - a SQL query showing the current anchor average for today
    - a SQL query showing the current peak average for today
    - a SQL query showing the critical peak average for the season, to date.
3. Create each SQL sensor using the SQL integration and copy the query text to each.
4. Ensure the output column is set to "avg"
5. In advanced options, set the unit of measurement to "kWh"
6. Save your SQL Sensor.
7. Test to see that your SQL sensor returns valid data.
8. For the purposes of the ESPHome example below, you should name your sensors thusly:
    - **WCO Anchor Avg** (SQL query showing the current anchor average for today.)
    - **WCO Peak Avg** (SQL query showing the current peak average for today.)
    - **WCO Critical Avg** (SQL query showing the critical peak average for the season, to date.)

## Using the SQL Sensors with Custom ESPHome Sensors

1. This section explains the wco.yaml custom package that can be added into any ESPHome configuration that monitors partial or whole house energy consumption.




