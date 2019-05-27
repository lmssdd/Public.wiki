## Installing Emonhub
Emonhub requires the following dependencies:

Mosquitto: (see http://mosquitto.org/2013/01/mosquitto-debian-repository)

```
wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
sudo apt-key add mosquitto-repo.gpg.key
cd /etc/apt/sources.list.d/
```

```
sudo wget http://repo.mosquitto.org/debian/mosquitto-stretch.list
```

Update apt information:

```
sudo apt-get update
```

```
sudo apt-get install -y mosquitto python-pip python-serial python-configobj python-requests
sudo pip install paho-mqtt
```

It is recommended to turn off mosquitto persistence

```
sudo nano /etc/mosquitto/mosquitto.conf
```

Set
`persistence false`

Install the emon-pi variant of emonhub:

```
git clone https://github.com/openenergymonitor/emonhub.git
cd emonhub
sudo ./install.sh
```

At the prompt:
```
Apply raspberrypi serial configuration?
```

type: **1**

Then:
```
cp /etc/emonhub/emonhub.conf /home/pi/data/emonhub.conf
```

To view the emonhub log via terminal on the emonpi or emonbase:

```
journalctl -f -u emonhub -n 1000
```

To test emonhub is publishing MQTT
```
tail -f /var/log/emonhub/emonhub.log 
```

## Installing InfluxDB
```
curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
echo "deb https://repos.influxdata.com/debian stretch stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
sudo apt update
sudo apt install influxdb  
sudo systemctl enable influxdb
sudo systemctl start influxdb 
influx
CREATE DATABASE topics
```

For a simplistic setup, open /etc/influxdb/influxdb.conf and enable the http endpoint, the bind-address and set auth-enabled to false:

```
[http]
  # Determines whether HTTP endpoint is enabled.
  enabled = true

  # The bind address used by the HTTP service.
  bind-address = ":8086"

  # Determines whether user authentication is enabled over HTTP/HTTPS.
  auth-enabled = false
```

Then restart the influxd service with: _sudo service influxd restart_

Open _http://localhost:8083_ in a browser and the web interface of influx should appear

## Install Telegraf
```
sudo apt install telegraf
sudo systemctl enable telegraf
sudo systemctl start telegraf
```

edit Telegraf configuration file
```
sudo nano /etc/telegraf/telegraf.conf 
```

uncomment and modify the appropriate section as follows:
```
# Read metrics from MQTT topic(s)
[[inputs.mqtt_consumer]]
  ## MQTT broker URLs to be used. The format should be scheme://host:port,
  ## schema can be tcp, ssl, or ws.
  servers = ["tcp://localhost:1883"]

  ## QoS policy for messages
  ##   0 = at most once
  ##   1 = at least once
  ##   2 = exactly once
  ##
  ## When using a QoS of 1 or 2, you should enable persistent_session to allow
  ## resuming unacknowledged messages.
  qos = 0

  ## Connection timeout for initial connection in seconds
  connection_timeout = "30s"

  ## Maximum messages to read from the broker that have not been written by an
  ## output.  For best throughput set based on the number of metrics within
  ## each message and the size of the output's metric_batch_size.
  ##
  ## For example, if each message from the queue contains 10 metrics and the
  ## output metric_batch_size is 1000, setting this to 100 will ensure that a
  ## full batch is collected and the write is triggered immediately without
  ## waiting until the next flush_interval.
  # max_undelivered_messages = 1000

  ## Topics to subscribe to
  topics = [
    "telegraf/host01/cpu",
    "telegraf/+/mem",
    "sensors/#",
    "emon/emontx3/pulse",
  ]

  # if true, messages that can't be delivered while the subscriber is offline
  # will be delivered when it comes back (such as on service restart).
  # NOTE: if true, client_id MUST be set
  persistent_session = false
  # If empty, a random client ID will be generated.
  client_id = "Telegraf"

#   ## username and password to connect MQTT server.
#   # username = "tdm"
#   # password = "tdm"
#
#   ## Optional TLS Config
#   # tls_ca = "/etc/telegraf/ca.pem"
#   # tls_cert = "/etc/telegraf/cert.pem"
#   # tls_key = "/etc/telegraf/key.pem"
#   ## Use TLS but skip chain & host verification
#   # insecure_skip_verify = false
#
  ## Data format to consume.
  ## Each data format has its own unique set of configuration options, read
  ## more about them here:
  ## https://github.com/influxdata/telegraf/blob/master/docs/DATA_FORMATS_INPUT.md
  data_format = "value"
  data_type   = "float"
```

then restart the service:
```
sudo systemctl restart telegraf
```


## Install Grafana
```
wget https://dl.grafana.com/oss/release/grafana-rpi_6.2.0_armhf.deb 
sudo dpkg -i grafana-rpi_6.2.0_armhf.deb 
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable grafana-server
sudo /bin/systemctl start grafana-server
```



