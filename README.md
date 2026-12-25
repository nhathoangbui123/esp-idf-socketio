# Socket.IO client for ESP-IDF

A Socket.IO client component for ESP32 projects. It uses the ESP-IDF HTTP client and WebSocket client.

## Install

Add it to the `components` folder of your project:

```bash
git submodule add https://github.com/nhathoangbui123/esp-idf-socketio.git components/esp-idf-socketio
```

The component needs `esp_websocket_client`. In ESP-IDF v5 and later, add it from the component registry:

```bash
idf.py add-dependency "espressif/esp_websocket_client"
```

## Main functions

| Function | Use |
|---|---|
| `sio_client_init` | Create a client from a config |
| `sio_client_begin` | Connect to the server |
| `sio_send_string` | Send an event with text data |
| `sio_send_packet` | Send a packet |
| `sio_client_is_connected` | Check the connection |
| `sio_client_close` | Close the connection |
| `sio_client_destroy` | Free the client |

Events are sent through the ESP-IDF event loop with the `SIO_EVENT` base. See `include/sio_client.h` for the full API.

## Settings

Run `idf.py menuconfig` and open **socketio-esp-idf** to change the Engine.IO version, URL path, namespace, number of sockets and queue size. Only Engine.IO version 4 is tested.
