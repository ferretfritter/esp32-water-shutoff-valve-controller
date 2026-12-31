# Water Shutoff Valve Controller

ESPHome firmware for a motorized main water shut-off valve, with live position feedback in Home Assistant.

- **Valve:** KLD20S BD3O, 24 V DC (Rheem / North Star 7388598)
- **Board:** ESP32_Relay_X4 (ESP32 with 4 relays)
- **Built with:** ESPHome 2026.12.3, ESP-IDF

> **Use at your own risk.** This is a personal project, not a certified safety device. Test it with your own valve before you connect it to a water supply, and keep a manual shutoff within reach.

## How it works

- **Power stays on at both ends.** The valve's position signals only exist while it has power, so the firmware holds power after a verified move and watches the position live.
- **It never fights the manual knob.** If the position signal is lost, power is cut at once.
- **Nothing moves while the position is unknown.** After a hand-turned knob or a failed move, normal Open and Close are refused until someone presses a **Regain Electronic Control** button or a panel button.
- **After a restart** it gives one "close" pulse of at most 0.75 s to read the position. If the valve is fully open or closed, it holds that end. If it is partway, power is cut.
- **Cycles** counts completed moves over the valve's life. It is kept through restarts and firmware updates.

## Wiring

| From | To |
|---|---|
| 24 V + | Board DC input +, and through a 1 A fuse to Relay 1 COM and Relay 2 COM |
| 24 V − | Board DC input −, and valve black |
| Relay 1 NO | Valve red / pink (power; closes the valve on its own) |
| Relay 2 NO | Valve green (open command) |
| Valve brown | Board GND (signal common) |
| Valve blue | GPIO21 (open signal) |
| Valve yellow | GPIO19 (closed signal) |

Optional panel:

| Part | Connect to |
|---|---|
| WATER ON button (hold 2 s) | GPIO18 and GND |
| WATER OFF button | GPIO22 and GND |
| WATER ON light | GPIO16 and GND |
| WATER OFF light | GPIO17 and GND |

Wire colors can differ between valves, so check yours first.

## Install

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your own values.
2. Connect the board by USB and run:

   ```bash
   esphome run water-shutoff-valve.yaml
   ```

3. Add the device in Home Assistant when it is discovered.

Later updates can go over Wi-Fi with the same command.

## Home Assistant entities

| Entity | What it shows |
|---|---|
| Water Shutoff Valve | Open and close control |
| Position | Open, Closed, Opening, Closing, Manual control, Unknown |
| Problem | OK, or why control was lost (below) |
| Regain Electronic Control - Open / Close | Take back control and move to that end |
| Cycles | Completed moves over the valve's life |
| Travel Time | How long to wait for the end signal (8 to 20 s) |
| Online, Uptime, RSSI, IP Address, MAC Address, ESP Temperature, Firmware Version | Board status |

**Problem** can read: OK, Checking position, Unknown position, Manually moved from open, Manually moved from closed, Failed to open, Failed to close, Regaining electronic control.

A Home Assistant valve cannot show "unknown", so the valve entity reads **open** whenever the position is not confirmed. Use **Position** and **Problem** for the real status.

## Leak automations

Press **Regain Electronic Control - Close** instead of closing the valve entity. A normal close is refused while the position is unknown; the button works in every state.

```yaml
actions:
  - action: button.press
    target:
      entity_id: button.water_shutoff_valve_regain_electronic_control_close
```

Your entity ID may differ. Check afterwards that **Position** reads `Closed`.

## Tested so far

Tested on the real valve, without water connected: opening and closing, restarts while open, closed and partway, turning the knob while held open, and holding power for 3 minutes at each end.

Not tested yet: the panel buttons and lights, holding power for hours, and operation under water pressure.
