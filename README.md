# ESP32 Water Shutoff Valve Controller

ESPHome firmware for a motorized main water shut-off valve, with live position feedback in Home Assistant.

- **Valve:** KLD20 BD3O, 24V DC (Rheem part number 7388598)
- **Board:** ESP32_Relay_X4 (ESP32 with 4 relays)
- **Built with:** ESPHome 2026.12.3, ESP-IDF

> **Use at your own risk.** This is a personal project, not a certified safety device. Test it with your own valve before you connect it to a water supply, and keep a manual shutoff within reach.

## Parts list

| Part | Product used |
|---|---|
| Water Shutoff Valve | [Rheem #7388598 \| KLD20, Wiring BD3O](https://www.homedepot.com/p/Rheem-Preferred-Series-Remote-Water-Shut-Off-Valve-7388598/316362390) |
| ESP32 Board | [ACEIRMC ESP32 4-Way Channel 5V Relay Module](https://www.amazon.com/dp/B0DCZ549VQ) |
| Open Switch | [16mm Thin Momentary Push Button Switch, 12V-24V DC, IP67, 50mA, Green, 3-pack](https://www.amazon.com/dp/B0HM33FK84) |
| Close Switch | [16mm Thin Momentary Push Button Switch, 12V-24V DC, IP67, 50mA, Red, 3-pack](https://www.amazon.com/dp/B0HM32BQZ8) |
| 24VDC Power Supply | [24V Power Adapter Compatible with Shark HP071 & HP072 Series Air Purifiers](https://www.amazon.com/dp/B0HH8YB672) |
| DC Input Jack | [5.5 x 2.1mm DC Power Jack, Threaded Female Panel Mount, with Cover Cap, 6 sets (OLA012)](https://www.amazon.com/dp/B0D9B7WR23) |
| Transistors (x2) | 2N3904 NPN |
| Resistors (x2) | 1 kΩ, 1/4W |

## The valve

<p>
  <a href="images/valve-kld20-full.png?raw=true"><img src="images/valve-kld20-full.png" alt="Top of the blue KLD20 valve actuator, showing the rating label, the position window with its red line, and the manual knob" width="41%"></a>
  <a href="images/valve-connector-caps.svg?raw=true"><img src="images/valve-connector-caps.svg" alt="Valve connector pinout: pin 1, at the notched end, is pink, then green, black, yellow, brown and blue" width="56.76%"></a>
</p>

The KLD20 is a 24V motor-operated valve that holds its last position if power is lost. The valve should be energized continuously. Internal circuitry requires power to provide Open Signal or Closed Signal continuity with Signal Common. Internal limit switches cut motor current at the end of travel so there is no risk of damage to the motor.

When a switch closes at the end of travel, it provides continuity between Signal Common (brown) and the matching signal wire: Open Signal (blue) when fully open, or Closed Signal (yellow) when fully closed. These limit switches will not provide output when in manual mode.

The position window shows the valve state: a horizontal red line is open, a vertical red line is closed.

If power is lost, the valve can be operated manually by pulling the knob out and rotating it. Full travel is about 25 turns with minimal resistance. The limit switches are electronic only and there are no physical stops, so use the position window to tell when the valve is fully open or closed. After manual operation, the valve must be cycled electronically before the signal outputs work again.

## The board

<a href="images/relay-board-full.jpg?raw=true"><img src="images/relay-board-full.jpg" alt="ESP32 relay board with an ESP32-WROOM-32E module, four blue relays, and green screw terminals along the top and bottom" width="500"></a>

ESP32_Relay_X4, with an ESP32-WROOM-32E module and four relays. The 24V supply goes to the top terminals marked **7-30V** (+) and **GND** (−). The relay terminals are along the bottom, with relay 1 on the left.

## How it works

- **Power stays on at both ends.** The valve's position signals only exist while it has power, so the firmware holds power after a verified move and watches the position live.
- **It never fights the manual knob.** If the position signal is lost, power is cut at once.
- **Nothing moves while the position is unknown.** After a hand-turned knob or a failed move, normal Open and Close are refused until someone presses a **Regain Electronic Control** button or a panel button.
- **After a restart** it gives one "close" pulse of at most 0.75s to read the position. If the valve is fully open or closed, it holds that end. If it is partway, power is cut.
- **Cycles** counts completed moves over the valve's life. It is kept through restarts and firmware updates.

## Valve connector pinout

The valve's cable ends in a **6-pin JST-XH female connector with 2.54mm pitch**. Pin 1 is at the end with the small notch (the circuit 1 mark).

| Pin | Wire | Function | Connects to |
|---|---|---|---|
| 1 | Pink | +24V power (closes the valve on its own) | Relay 1 NO |
| 2 | Green | Open command (+24V, along with pink) | Relay 2 NO |
| 3 | Black | 24V − | 24V − |
| 4 | Yellow | Closed signal: joins brown when fully closed | GPIO19 |
| 5 | Brown | Signal common | Board GND |
| 6 | Blue | Open signal: joins brown when fully open | GPIO21 |

The signals only work while the valve has power.

This is the order on one Rheem 7388598 valve, so check the wire colors on yours before applying power. The firmware calls the pink wire "red".

## Wiring

| From | To |
|---|---|
| 24V + | Board DC input +, and through a 1 A fuse to Relay 1 COM and Relay 2 COM |
| 24V − | Board DC input −, and valve black |
| Relay 1 NO | Valve pink (power; closes the valve on its own) |
| Relay 2 NO | Valve green (open command) |
| Valve brown | Board GND (signal common) |
| Valve blue | GPIO21 (open signal) |
| Valve yellow | GPIO19 (closed signal) |

Optional panel:

| Part | Connect to |
|---|---|
| WATER ON button (hold 2s) | GPIO18 and GND |
| WATER OFF button | GPIO22 and GND |

The button lights run on 12-24V, so the ESP32 switches each one through a transistor:

| Connection | Green light (WATER ON) | Red light (WATER OFF) |
|---|---|---|
| Light + | 24V +, after the 1 A fuse | 24V +, after the 1 A fuse |
| Light − | Collector of transistor 1 | Collector of transistor 2 |
| Transistor base | GPIO16, through a 1 kΩ resistor | GPIO17, through a 1 kΩ resistor |
| Transistor emitter | Board GND | Board GND |

2N3904 legs, with the flat side facing you and the legs pointing down, left to right: emitter, base, collector.

### Switch Control

| To | Do this |
|---|---|
| Open the valve | Hold the open switch until the valve starts to move, about 2s |
| Close the valve | Press the close switch once |
| Regain control after manual operation | Same as above, for the position you want |
| Reset Wi-Fi | Hold both switches for 10s. The lights alternate, then both turn solid when the reset starts |

A Wi-Fi reset makes the board forget its network and restart with its setup hotspot. The valve does not move while both switches are held, and the Cycles count is kept. To enter the new network, see [Wi-Fi setup](#wi-fi-setup).

If the valve is already in the position you ask for, and the signals confirm it, the relays are not cycled. That switch's light flashes 3 times instead.

Open and Close from Home Assistant or HomeKit also leave the relays alone in that case, without the flashes. The **Regain Electronic Control** buttons always do the full move.

What the lights show:

| Light | Meaning |
|---|---|
| Solid | Position verified and valve powered |
| 3 quick flashes, one light | Valve is already in that position |
| Breathing, one light | Valve is opening (green) or closing (red) |
| Breathing, both lights | Checking the position after a restart |
| Alternating between the two lights | Both switches held: Wi-Fi reset counting down |
| Fast blinking, both lights | Error: position unknown, regain control |

## Install

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your own values.
2. Connect the board by USB and run:

   ```bash
   esphome run water-shutoff-valve.yaml
   ```

3. Connect the board to your Wi-Fi (see below).
4. Add the device in Home Assistant when it is discovered.

Later updates can go over Wi-Fi with the same command, and keep the saved network.

### Wi-Fi setup

Used for a new board and after a Wi-Fi reset:

1. On a phone or computer, join the hotspot **Water Valve Fallback**. It has no password.
2. The setup page should open by itself. If not, go to `http://192.168.4.1`.
3. Choose your network and enter its password.

The hotspot only appears on a new board or after a Wi-Fi reset. If your Wi-Fi goes down, the board keeps trying to reconnect on its own.

## Home Assistant entities

| Entity | What it shows |
|---|---|
| Water Shutoff Valve | Open and close control |
| Position | Open, Closed, Opening, Closing, Manual control, Unknown |
| Problem | OK, or why control was lost (below) |
| Regain Electronic Control - Open / Close | Take back control and move to that end |
| Cycles | Completed moves over the valve's life |
| Travel Time | How long to wait for the end signal (8 to 20s) |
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

Not tested yet: the panel buttons and lights, the Wi-Fi reset on the real board, holding power for hours, and operation under water pressure.
