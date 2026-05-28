# Zigbee2MQTT Direct Home Assistant Add-on Repository

This repository packages the experimental Zigbee2MQTT Direct branch as a Home Assistant add-on.

The add-on runs Zigbee2MQTT as the external Zigbee gateway app and exposes the Direct WebSocket/JSON-RPC API used by the `z2m_direct` Home Assistant integration.

## Installation

1. Open Home Assistant.
2. Go to **Settings > Add-ons > Add-on Store**.
3. Open the top-right menu and choose **Repositories**.
4. Add this repository URL:

   ```text
   https://github.com/dmatscheko/z2m_direct_addon
   ```

5. Install **Zigbee2MQTT Direct**.
6. Configure your Zigbee adapter path.
7. Start the add-on.

Then install the Home Assistant integration from:

```text
https://github.com/dmatscheko/z2m_direct_homeassistant
```

Point the integration to:

```text
Host: localhost
Port: 8099
Path: /api/homeassistant/direct
```

## Development Note

This is experimental packaging for testing the Direct API. It builds Zigbee2MQTT from:

```text
https://github.com/dmatscheko/zigbee2mqtt/tree/z2m-direct-ha-api
```

The add-on does not require an MQTT broker when used with the Direct integration.
