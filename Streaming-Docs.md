If a user specifies a `sensor_network` or lists of `nodes`, `features_of_interest`, and/or `sensors`, they will only be streamed data that satisfies these parameters. If no parameters are specified, the default is to stream all data from ArrayOfThings.

Any invalid parameters and other errors will be emitted as `internal_error` events. If all parameters are valid and no errors occur, the client will begin receiving `data` events from the socket.

The example code below starts a socket client that will print any `internal_error` and all temperature `data` from the HTU21D sensor on nodes 00A and 00B

**Sample Node.js Client**

Using the socket.io-client module: http://socket.io/docs/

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

**Sample Python Client**

Using the socketIO-client package: https://pypi.python.org/pypi/socketIO-client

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