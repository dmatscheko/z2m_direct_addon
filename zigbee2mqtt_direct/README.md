# Zigbee2MQTT Direct

This add-on runs the experimental Zigbee2MQTT Direct branch and exposes a brokerless Home Assistant Direct API.

Install the `z2m_direct` Home Assistant integration separately, then connect it to:

```text
Host: localhost
Port: 8099
Path: /api/homeassistant/direct
```

## Configuration

### `serial_port`

The Zigbee coordinator device path.

Examples:

```text
/dev/serial/by-id/usb-Silicon_Labs_...
/dev/ttyUSB0
tcp://192.168.1.10:6638
```

### `adapter`

The Zigbee adapter type. Supported values:

- `zstack`
- `ember`
- `deconz`
- `zigate`
- `zboss`

### `direct_port`

The port for the Home Assistant Direct WebSocket/JSON-RPC API.

### `direct_path`

The WebSocket path for the Direct API.

### `direct_auth_token`

Optional bearer token. If set, configure the same token in the Home Assistant integration.

### `frontend_enabled`

Enables the Zigbee2MQTT frontend.

### `permit_join`

Starts Zigbee2MQTT with joining enabled or disabled.

### `advanced`

Optional object merged into Zigbee2MQTT's `advanced` configuration block.

Example:

```yaml
advanced:
  channel: 15
  network_key: GENERATE
  pan_id: GENERATE
  ext_pan_id: GENERATE
```

## Notes

This package is experimental and intended for Direct API testing. MQTT mode remains available in Zigbee2MQTT itself, but this add-on generates a Direct-only configuration.
