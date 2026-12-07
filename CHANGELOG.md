# Changelog

All notable changes to the Pila Home Assistant integration.

## Unreleased

### Added
- **Battery mode** select (firmware 1.4+): `auto`, `charge`, `self_consumption`, or `passthrough`. Home Assistant can now decide when each Pila charges and when it runs your loads from the battery, while staying on the grid. Shows the mode Pila is actually in.
- **Charge power** number: how fast Pila charges in `charge` mode, so an automation can follow your solar surplus.
- Example automations: charge Pila only from excess solar, and run from the battery during peak rates.

### Changed
- **Grid mode** is now **Site grid mode**, since it takes every Pila in your home off the grid at once. Existing entity IDs stay the same until you recreate them.
- Temperature sensors: **Battery Max Temperature**, **Battery Min Temperature**, **Internal Max Temperature**, and **CPU Temperature**.
- Fridge and freezer sensor entities: temperature, humidity, and light for each Pila sensor paired to an appliance.
- Initial public documentation.
- **Send solar readings to Pila** blueprint. Home Assistant sends your solar production, and optionally your grid power, to Pila on `pila/solar`, so Pila can charge from your excess solar.

## October 14, 2026

### Changed
- Home Assistant settings are shared across all the Pilas in your home. **Save & Connect**, **Disconnect**, and **Forget Home Assistant** on any Pila apply to every Pila right away.

## 1.2

### Added
- Auto-recovery from Home Assistant Core restarts, Mosquitto restarts, and HA OS reboots — no more manual reconnect after an HA restart.
- `pila/availability/{device_id}` retained topic (`online` / `offline`) used as Pila's LWT on the HA broker. Discovery config now declares `availability_topic`, so all entities flip to **Unavailable** in HA within ~90s of a connection loss and recover automatically.
- Subscription to `homeassistant/status` so Pila republishes discovery + state on every HA Core `online` event.

### Changed
- MQTT client now uses paho-mqtt auto-reconnect (1s → 120s exponential backoff). Previously, a single broker disconnect was terminal until manual reconnect.

### Changed
- Per-outlet entity names now prefer the user-assigned appliance name (set in the Pila app) over the orientation-based default.
- Grid mode select simplified to `on_grid` / `off_grid` only.
- Friendlier entity names across the board (e.g. "Aggregated load" → "Total Usage").
- "Battery state" replaced with **Pila Status**, a human-readable summary string.
- "Grid status" + "Grid connection mode" consolidated into a single **Grid Status** entity.

### Removed
- **Power target** number entity (was write-only with no state feedback).
- **Battery full capacity** sensor (rarely useful in Home Assistant).
- `import_target` and `export_target` options on Grid mode select.

### Pending
- **Pila Lifetime Export** sensor — will ship alongside backfeeding support.
- **Lifetime Solar Production** sensor — will ship once solar production reporting is ready.
