# IoT Security Monitoring on AWS

A Raspberry Pi temperature sensor that sends live readings to AWS, and a monitoring server that watches its MQTT traffic for attacks.

For a course project, I wired up the sensor, connected it to the cloud with certificates, and set up an intrusion detection and dashboard stack on EC2. Then I sent attack traffic from the Pi to test the monitoring.

<img src="docs/images/raspberry-pi-sensor.jpg" width="320" alt="Raspberry Pi wired to the MCP9808 temperature sensor">

## How it works

```mermaid
flowchart LR
  S["MCP9808 sensor"] --> P["Raspberry Pi 3B<br/>Python"]
  P -->|"MQTT over mutual TLS, port 8883"| A["AWS IoT Core"]
  P -->|"simulated attacks, port 1883"| M
  subgraph EC2["EC2 monitoring server"]
    M["Mosquitto broker"]
    R["Suricata"] --> F["Filebeat"] --> E["Elasticsearch"] --> K["Kibana"]
  end
  M -.->|"traffic inspected"| R
  EC2 -->|"VPC Flow Logs"| B["S3"]
```

- **Sensor to cloud:** the Pi reads the temperature every 5 seconds and publishes it to AWS IoT Core. The device signs in with its own certificate.
- **Monitoring:** Suricata inspects traffic to the EC2 server. Filebeat splits its alerts into fields, and Kibana charts them.
- **Attack simulation:** the Pi sends message floods and oversized messages to a test broker while the real sensor data keeps flowing.
- **Network logs:** VPC Flow Logs record every accepted and rejected connection to S3.

## Results

- Live sensor data reached AWS IoT Core while the attack traffic was running.
- Suricata flagged the Pi's MQTT traffic, and the alerts appeared in Kibana by source, rule and priority.
- A 20-minute flow log sample showed how quickly a public server gets scanned: **196 of 272 records were rejected connections, from 177 different addresses.** Telnet was the most probed port.

![The simulation running on the Raspberry Pi](docs/images/simulation-running.png)

![Suricata alerts over time in Kibana](docs/images/kibana-alerts-over-time.png)

## Problems I solved

- **Kibana could not group the alerts.** Suricata's text log is one long string per alert. I added a Filebeat `dissect` step that splits it into source, rule, priority and other fields.
- **The sensor returned nothing.** The wiring was right, but the Pi's I2C interface was switched off.
- **The server ran low on disk.** I grew the EC2 volume and extended the file system for Elasticsearch and the Suricata logs.

## What I would change for real use

This was a short-lived lab. SSH, MQTT and Kibana were open to the internet, the test broker accepted anonymous connections, and Kibana used plain HTTP. In production I would:

- limit SSH and Kibana to known addresses or a VPN
- require TLS and a login on the broker
- turn on HTTPS for Kibana
- limit the IoT policy's connect permission to one device

## Code

The project design, starter scripts and detection rules came from the course, so they are not published here. This repo has my write-up, my pictures and the alert parser I added:

- [`detection/suricata-dissect.yml`](detection/suricata-dissect.yml) splits Suricata's text alerts into searchable fields for Kibana.

## About

Group project for Security for Cloud and Internet of Things at Seneca Polytechnic, Summer 2026.

**Mahir Vahora** · [github.com/mahirv099](https://github.com/mahirv099)
