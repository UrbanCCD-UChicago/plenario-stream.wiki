Specify a `sensor_network` and lists of `nodes`, `features_of_interest`, and/or `sensors`. If no parameters are specified, the default is to stream all data from ArrayOfThings.

Any invalid parameters and other errors will be emitted as `internal_error` events. If all parameters are valid and no errors occur, the client will begin receiving `data` events from the socket.

```python
import json
from socketIO_client import SocketIO

socketIO = SocketIO("localhost", 8081, params={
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