## Requirements

On Edge node Prometheus server and the two exporters need to be installed.

## Node Exporter
Node exporter collects OS metrics for the underlying Edge Cloud machine.<br/>
- Install Node exporter on Edge node:<br/>
https://prometheus.io/docs/guides/node-exporter/

## Amarisoft Exporter


## Prometheus server
Prometheus server scrapes both exporters (targets), performs filtering on collected metrics and publishes to remote Influx DB.

- Install Prometheus server either as [standalone](https://prometheus.io/docs/prometheus/latest/getting_started/) or using [Docker image](https://hub.docker.com/r/prom/prometheus/)

- Configure targets to scrape, remote write to Influx DB and metrics filtering using a config.yml:

```yaml
# Remote write configuration for Influx
remote_write:
  - url: "http://{influx_host}:{port}/api/v1/prom/write?db={db}&u={user}&p={pass}"
scrape_configs:
  - job_name: ‘amari exporter’
    scrape_interval: 5s
    static_configs:
      - targets: ["{job_ip}:{job_port}"]
  - job_name: 'node_exporter_dellEdge'
    scrape_interval: 15s
    static_configs:
      - targets: ["{job_ip}:{job_port}"]
```