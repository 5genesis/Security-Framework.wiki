## Prerequisites
On the Core DC machine we need Docker, Python3.7, Grafana, Influx DB installed
<br/>

### Docker
* Install Docker for your operating system (https://docs.docker.com/get-docker/)
* Build Docker container from Dockerfile (from directory, where Dockerfile is located):
> docker build –t 5g_anomaly_detection –f Dockerfile .

### Python
* Tested with Python 3.7.0 and pip 10.0.1
* Required Python packages: pandas, numpy, scikit-learn, jsonschema, matplotlib, keras (2.3.1), tensorflow (2.2.1), tensorflow-cpu (2.2.1), h5py, influxdb
* All required packages with tested versions can be installed from requirements.txt file using the command (from directory, where requirements.txt is located):
> pip install –r requirements.txt

### Grafana
Grafana can be installed either locally (https://grafana.com/docs/grafana/latest/installation/) or within a Docker container (https://hub.docker.com/r/grafana/grafana). <br/> After installation, two data sources must be set: a Prometheus data source and an InfluxDB data source. After that the created dashboard can be imported from a json file (ui/threat-detection-ui.json).

### Influx DB
* Install Influx DB https://docs.influxdata.com/influxdb/v2.0/get-started/
* Create a database for prometheus metrics to be stored as measurements
<br/>

In addition, there are certain columns in some measurements, which require specific values:  
* node_cpu_seconds_total:
  + cpu: must has values 0 and 1. These two are used for collecting and aggregating metrics.
* node_network_receive_bytes_total/ node_network_transmit_bytes_total:
  + device: enp1s0, enp0s20u1 and ppp0 are used for collecting metrics and aggregating received and transmitted bytes and their rate.
* ul_bitrate/dl_bitrate:
  + cellId: There are two values for cellId: 1 and 2. cellId 1 is used for LTE connections and cellId 2 is used for 5G connections. The algorithms collects metrics only from cellId 2, which are 5G related.

[[https://github.com/5genesis/Security-Framework/blob/main/anomaly%20detection/ui/static/images/Influx.png | height=300]]

## Execution
### Autoencoder


### Grafana
After configuring data sources and importing the custom dashboard we get the following image:  

[[https://github.com/5genesis/Security-Framework/blob/main/anomaly%20detection/ui/static/images/Grafana.png | height=300]]
