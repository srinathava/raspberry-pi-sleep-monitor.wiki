# Setup

The sleep monitor can optionally be setup to log motion and oximeter sats to an InfluxDB database which can then be visualized by Grafana on any web browser.

[[images/grafana_dashboard.png]]

To set up this up, run the following script from this repo:

     ./setup_grafana.sh

**NOTE** The above script will download and install InfluxDB, Grafana and also configure them according to the setings in this repo. In particular, it will overwrite `/etc/influxdb/influxdb.conf` using the included file of the same name in this repo. If you have an existing InfluxDB installation, you might want to edit the script above to skip this step. Note that the port numbers of an InfluxDB installation by default will not work with the included datasource file `grafana_datasource.json`. If you have an existing InfluxDB installation you wish to use, you will need to modify the following files:

1. `grafana_datasource.json`: Change the port numbers there.
2. `InfluxDbLogger.py`: Change teh port numberes and user name/passwords in there.

# Use

Once it is setup, you can navigate to:

     http://raspberrypi.local:3000/dashboard/db/sleep-monitor?refresh=5s&orgId=1&from=now-30m&to=now
