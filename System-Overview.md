[[https://cloud.githubusercontent.com/assets/19937363/18011829/5cce3778-6b7c-11e6-8416-6def655dabfb.png]]
**Overview:**

This document will outline Plenario's entire sensor network system, from data reception, through processing, databasing, querying, and streaming.

**Receiving Data:**

The Beehive (or, in the future, other sensor network servers) will send data to an AWS Kinesis stream as a stringified JSON document in the following format:
```javascript
{ "node_id": "00A",
  "node_config": "011ab78",
  "datetime": "2016-08-05T00:00:08.246000",
  "sensor": "HTU21D",
  "data": {     
      "temperature": 37.90,
      "humidity": 27.48} }
```