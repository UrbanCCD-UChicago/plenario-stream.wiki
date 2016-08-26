[[https://cloud.githubusercontent.com/assets/19937363/18011829/5cce3778-6b7c-11e6-8416-6def655dabfb.png]]
**Purpose:**

This document will outline Plenario's entire sensor network system, from data reception through processing, databasing, querying, and streaming.

**Storing Metadata:**

In order for Plenario to process and store data correctly, it needs metadata regarding the sensor network as a whole, as well as its nodes, sensors, and features of interest. This metadata is added through Plenario's Apiary admin page, which interfaces with Postgres. Our metadata model was largely informed by the OGC's [SensorThings API](https://en.wikipedia.org/wiki/SensorThings_API)

The sensor network is the top-level unit, representing a collection of nodes managed by the same organization. The following table is an example of sensor network metadata stored in Postgres.

_Sensor Networks:_
```sql
     name      |           info
---------------+---------------------------
 ArrayOfThings | {"name": "ArrayOfThings",
               |  "maintainerEmail": "data.engineer@uchicago.edu",
               |  "description": "Brief description of this sensor network.",
               |  "infoLink": "https://arrayofthings.github.io/developers",
               |  ... } 
```
A node is a collection of sensors with the same location. This table shows how node metadata is stored in Postgres, where location is a PostGIS point type.

_Nodes:_
```sql
 id  | sensor_network |               location              |              info
-----+----------------+-------------------------------------+-------------------------------
 00A | ArrayOfThings  | 0101000020E610000055C1A8A44EE855400 | {"dateDeployed": "2016-08-25",
     |                |                                     |  "height": {"value": 5,
     |                |                                     |             "unit": "meters"},
     |                |                                     |  ... }
```
Features of interest are the features of the physical world that sensors measure. These features of interest apply to all nodes and sensors within the network. That allows the network maintainer to enable queries against heterogeneous sensors that are measuring the same physical thing. Let's say one feature is temperature. Even if some nodes have temperature sensor A and some have temperature sensor B, the network maintainer can say these both apply to the temperature feature as long as they both fulfill that feature's requirements. That is, they report in the correct units.

The `observed_properties` column in Postgres contains an array of JSON objects, for which the name and SQL type are required. Additional fields are informational only.

_Features of Interest:_
```sql
      name      |                  observed_properties
----------------+-------------------------------------------------------
 temperature    | [{"name": "temperature", "type": "DOUBLE PRECISION", "unit": "degrees celsius",
                |   "description": "external air temperature"}]
 magneticField  | [{"name": "x", "type": "DOUBLE PRECISION", "unit": "gauss"},
                |  {"name": "y", "type": "DOUBLE PRECISION", "unit": "gauss"},
                |  {"name": "z", "type": "DOUBLE PRECISION", "unit": "gauss"}]
```
Each node may contain many sensors. In order to map the data Plenario receives from a sensor to the correct broadly queriable property, the `observed_properties` column in Postgres contains a JSON document where each key is the key received from the sensor data, and the corresponding value is a specific property of a feature of interest, notated `feature_of_interest`.`observed_property`

_Sensors:_
```sql
  name  |            observed_properties             |                      info
--------+--------------------------------------------+---------------------------------------------------
 TMP112 | {"Temperature": "temperature.temperature"} | {"datasheet": "http://www.mcs.anl.gov/tmp112.pdf",
        |                                            |  ... }
```
Additionally, Plenario holds a simple table that describes which nodes contain which sensors.
```sql
 node | sensor
------+-------
 00A  | TMP112
 00A  | HTU21D
 00B  | TMP112
```

**Storing Data:**

Once the necessary metadata exists in Postgres, Plenario can correctly stream and store sensor data.

Plenario stores sensor data in [AWS Redshift](https://aws.amazon.com/documentation/redshift/), a PostgreSQL-based relational database, maintaining separate tables for each feature of interest. This allows values measuring the same physical property that were received from different sensors to be quickly queried. 

The `node_config` column is a reference to a JSON document detailing all necessary information about the node's hardware and software.

_Temperature:_
```sql
 node_id |          datetime          | node_config | sensor | temperature
---------+----------------------------+-------------+--------+-------------
 00A     | 2016-08-25 21:44:56.455135 | 23f         | TMP112 | 61.73
 00B     | 2016-08-25 21:44:56.569562 | 21a         | TMP112 | 72.62
 01D     | 2016-08-25 21:44:57.569709 | 03q         | TMP112 | 87.95
 02B     | 2016-08-25 21:44:57.788473 | bb9         | TMP112 | 72.77
```
_Magentic Field:_
```sql
 node_id |          datetime          | node_config | sensor |   x   |   y   |   z   
---------+----------------------------+-------------+--------+-------+-------+-------
 010     | 2016-08-25 21:44:56.455135 | 26a         | TMP112 | 27.26 | 92.17 |  8.26
 006     | 2016-08-25 21:44:56.569562 | 00t         | TMP112 | 39.80 | 83.72 | 55.62
 00C     | 2016-08-25 21:44:57.569709 | 21a         | TMP112 | 98.16 |  8.98 | 76.12
 017     | 2016-08-25 21:44:57.788473 | dj9         | TMP112 | 37.26 | 27.25 | 11.90
```

**Inputing Data:**

In order to provide data to Plenario, the Beehive (or, in the future, other sensor network servers) will send data to an [AWS Kinesis](https://aws.amazon.com/documentation/kinesis/) stream as a stringified JSON document in the following format:
```javascript
{ "node_id": "00A",
  "node_config": "011ab78",
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "data": {     
      "Temp": 37.90,
      "Humidity": 27.48} }
```

This string is then read from the stream and parsed by the mapper, which splits and inserts the data into the correct feature of interest table in Redshift. For the above example data, the mapper would use the following sensor metadata to assign the `"Temp"` data to the `temperature` property of the `temperature` feature of interest and the `"Humidity"` data to the `humidity` property of the `relativeHumidity` feature of interest.
```sql
  name  |            observed_properties             |                      info
--------+--------------------------------------------+---------------------------------------------------
 HTU21D | {"Temp": "temperature.temperature",        | {"datasheet": "http://www.mcs.anl.gov/HTU21D.pdf",
        |  "Humidity": "relativeHumidity.humidity"}  |  ... }
```
In addition, the mapper uses this mapping to format the incoming values into data packaged by feature of interest. This format is then emitted to clients in near real time through [socket.io](http://socket.io/docs/)
```javascript
{ "node_id": "00A",
  "node_config": "011ab78",
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "feature_of_interest": "temperature",
  "results": {     
      "temperature": 37.90} },
{ "node_id": "00A",
  "node_config": "011ab78",
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "feature_of_interest": "relativeHumidity",
  "results": {     
      "humidity": 37.90} }
```

**Streaming:**

If a user specifies a `sensor_network` or lists of `nodes`, `features_of_interest`, and/or `sensors`, they will only be streamed data that satisfies these parameters. If no parameters are specified, the default is to stream all data from ArrayOfThings.

Any invalid parameters and other errors will be emitted as `internal_error` events. If all parameters are valid and no errors occur, the client will begin receiving `data` events from the socket.

The example code below starts a socket client that will print any `internal_error` and all temperature `data` from the HTU21D sensor on nodes 00A and 00B

_Sample Node.js Client_

Using the [socket.io-client](http://socket.io/docs/) module 

```javascript
var socket = require('socket.io-client')('http://streaming.plenar.io?sensor_network=ArrayOfThings&' +
    'features_of_interest=temperature&' +
    'nodes=00A,00B&' +
    'sensors=HTU21D');

socket.on('data', function (data) {
    console.log(data);
});
socket.on('internal_error', function (err) {
    console.log(err);
});
```

_Sample Python Client_

Using the [socketIO-client](https://pypi.python.org/pypi/socketIO-client) package

```python
import json
from socketIO_client import SocketIO

socketIO = SocketIO("streaming.plenar.io", params={
    'sensor_network': 'ArrayOfThings',
    'features_of_interest': 'temperature',
    'sensors': ['HTU21D'],
    'nodes': ['00A', '00B']})

def on_data(data):
    print json.dumps(data)

def on_error(err):
    print json.dumps(err)

socketIO.on('data', on_data)
socketIO.on('internal_error', on_error)
socketIO.wait()
```
