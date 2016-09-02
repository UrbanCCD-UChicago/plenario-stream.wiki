**Purpose:**

This document will outline Plenario's entire sensor network system, including metadata and data storage, as well as data input, processing, and output.

**System Diagram:**
![AoT Pipeline](https://cloud.githubusercontent.com/assets/19937363/18027987/ffd1e210-6c37-11e6-9d2e-3b6d60547ae2.png)

**Storing Metadata:**

In order for Plenario to process and store data correctly, it needs metadata regarding the sensor network as a whole, as well as its nodes, sensors, and features of interest. This metadata is added through Plenario's Apiary admin page, which interfaces with Postgres. Our metadata model was largely informed by the OGC's [SensorThings API](https://en.wikipedia.org/wiki/SensorThings_API)

**Metadata Model:**
![metadatamodel](https://cloud.githubusercontent.com/assets/19937363/18027976/9f12bd50-6c37-11e6-91c7-9ec8b2cef5bb.png)

The sensor network is the top-level unit, representing a collection of nodes managed by the same organization. 

A node is a collection of sensors with the same location. A node belongs to a single sensor network.

Each node may contain many sensors. Many nodes from different networks may contain the same sensor models.

Features of interest are the features of the physical world that sensors measure. These features of interest apply to all nodes and sensors within the network. That allows the network maintainer to enable queries against heterogeneous sensors that are measuring the same physical thing. Let's say one feature is temperature. Even if some nodes have temperature sensor A and some have temperature sensor B, the network maintainer can say these both apply to the temperature feature as long as they both fulfill that feature's requirements. That is, they report in the correct units.

A single sensor may report values for multiple properties from multiple features of interest. A sensor may also report only a subset of the observed properties of a feature of interest.

The following table is an example of sensor network metadata stored in Postgres.

_Sensor Networks:_
```sql
      name       |           info
-----------------+---------------------------
 array_of_things | {"name": "Array Of Things",
                 |  "maintainerEmail": "data.engineer@uchicago.edu",
                 |  "description": "Brief description of this sensor network.",
                 |  "infoLink": "https://arrayofthings.github.io/developers",
                 |  ... } 
```
This table shows how node metadata is stored in Postgres, where location is a PostGIS point type.

_Nodes:_
```sql
 id  |  sensor_network  |               location              |              info
-----+------------------+-------------------------------------+-------------------------------
 00A | array_of_things  | 0101000020E610000055C1A8A44EE855400 | {"dateDeployed": "2016-08-25",
     |                  |                                     |  "height": {"value": 5,
     |                  |                                     |             "unit": "meters"},
     |                  |                                     |  ... }
```
The following features of interest table in Postgres contains an `observed_properties` column that stores an array of JSON objects, for which the name and SQL type are required. Additional fields are informational only.

_Features of Interest:_
```sql
      name      |                  observed_properties
----------------+-------------------------------------------------------
 temperature    | [{"name": "temperature", "type": "DOUBLE PRECISION", "unit": "degrees celsius",
                |   "description": "external air temperature"}]
 magnetic_field | [{"name": "x", "type": "DOUBLE PRECISION", "unit": "gauss"},
                |  {"name": "y", "type": "DOUBLE PRECISION", "unit": "gauss"},
                |  {"name": "z", "type": "DOUBLE PRECISION", "unit": "gauss"}]
```
In order to map the data Plenario receives from a sensor to the correct property, the sensor table in Postgres has an `observed_properties` column containing a JSON document where each key is the key received from the sensor data, and the corresponding value is a specific property of a feature of interest, notated `feature_of_interest`.`observed_property`

_Sensors:_
```sql
  name  |            observed_properties             |                      info
--------+--------------------------------------------+---------------------------------------------------
 TMP112 | {"Temperature": "temperature.temperature"} | {"datasheet": "http://www.mcs.anl.gov/tmp112.pdf",
        |                                            |  ... }
 UBQ120 | {"Mag X": "magnetic_field.x",              | {"datasheet": "http://www.mcs.anl.gov/UBQ120.pdf",
        |  "Mag Y": "magnetic_field.y",              |  ... }
        |  "Mag Z": "magnetic_field.z"}              |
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

Plenario stores sensor data in [AWS Redshift](https://aws.amazon.com/documentation/redshift/), a PostgreSQL-based relational database, maintaining separate tables for each feature of interest. This allows values from different sensors that measure the same physical property to be quickly queried. 

The `meat_id` column is a reference to a JSON document detailing all necessary information about the node's hardware, software, and calibration.

_temperature:_
```sql
 node_id |          datetime          |   meta_id   | sensor | temperature
---------+----------------------------+-------------+--------+-------------
 00A     | 2016-08-25 21:44:56.455135 | 23          | TMP112 | 61.73
 00B     | 2016-08-25 21:44:56.569562 | 21          | TMP112 | 72.62
 01D     | 2016-08-25 21:44:57.569709 | 03          | HTU21D | 87.95
 02B     | 2016-08-25 21:44:57.788473 | 93          | TGIF77 | 72.77
```
_magenticField:_
```sql
 node_id |          datetime          |   meta_id   | sensor |   x   |   y   |   z   
---------+----------------------------+-------------+--------+-------+-------+-------
 01A     | 2016-08-25 21:44:56.455135 | 26          | UBQ120 | 27.26 | 92.17 |  8.26
 00B     | 2016-08-25 21:44:56.569562 | 00          | UBQ120 | 39.80 | 83.72 | 55.62
 00C     | 2016-08-25 21:44:57.569709 | 22          | UBQ120 | 98.16 |  8.98 | 76.12
 01F     | 2016-08-25 21:44:57.788473 | 98          | GGMF90 | 37.26 | 27.25 | 11.90
```

**Data Input and Output:**

In order to provide data to Plenario, the Beehive (or, in the future, other sensor network servers) will send data to an [AWS Kinesis](https://aws.amazon.com/documentation/kinesis/) stream as a stringified JSON document in the following format:
```javascript
{ "node_id": "00A",
  "meta_id": 11,
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "data": {     
      "Temp": 37.90,
      "Humidity": 27.48} }
```

This string is then read from the stream and parsed by the mapper, which splits and inserts the data into the correct feature of interest table in Redshift. For the above example data, the mapper would use the following sensor metadata to assign the `"Temp"` data to the `temperature` property of the `temperature` feature of interest and the `"Humidity"` data to the `humidity` property of the `relative_humidity` feature of interest.
```sql
  name  |            observed_properties             |                      info
--------+--------------------------------------------+---------------------------------------------------
 HTU21D | {"Temp": "temperature.temperature",        | {"datasheet": "http://www.mcs.anl.gov/HTU21D.pdf",
        |  "Humidity": "relative_humidity.humidity"} |  ... }
```
The following rows are thus added to the appropriate feature of interest tables in Redshift.

_temperature:_
```sql
 node_id |          datetime          |   meta_id   | sensor | temperature
---------+----------------------------+-------------+--------+-------------
 00A     | 2016-08-05 00:00:08.246000 | 11          | HTU21D | 37.90
```
_relativeHumidity:_
```sql
 node_id |          datetime          |   meta_id   | sensor | humidity
---------+----------------------------+-------------+--------+----------
 00A     | 2016-08-05 00:00:08.246000 | 11          | HTU21D | 27.48
```
This data is then available to be queried by Plenario's query API

In addition, the mapper uses this mapping to format the incoming values into data packaged by feature of interest. This format is then emitted to clients in near real time through Plenario's streaming API with [socket.io](http://socket.io/docs/). See the [Streaming API Docs](https://github.com/UrbanCCD-UChicago/plenario-stream/wiki/Streaming-API-Docs) for more info.
```javascript
{ "node_id": "00A",
  "meta_id": 11,
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "feature_of_interest": "temperature",
  "results": {     
      "temperature": 37.90} },
{ "node_id": "00A",
  "meta_id": 11,
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "feature_of_interest": "relative_humidity",
  "results": {     
      "humidity": 27.48} }
```