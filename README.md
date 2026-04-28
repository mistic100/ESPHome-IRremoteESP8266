# IRremoteESP8266 components for ESPHome

This is a collection for `climate` implementations using the awesome [IRremoteESP8266](https://github.com/crankyoldgit/IRremoteESP8266) library.

For now only some protocols are implemented, please open an issue or an PR to add more.

It does NOT support receive mode.

**Supported platforms:**
- [fujitsu](#fujitsu)
- [fujitsu-264](#fujitsu-264)
- [panasonic](#panasonic)
- [electra](#electra)
- [samsung](#samsung)
- [sharp](#sharp)
- [mitsubishi](#mitsubishi)

## Usage

```yaml
esp32:
  framework:
    type: arduino

external_components:
  - source:
      type: git
      url: https://github.com/mistic100/ESPHome-IRremoteESP8266
    components: [ ir_remote_base, <platform_name> ]

remote_transmitter:
  pin: GPIOXX
  carrier_duty_percent: 50%

climate:
  - platform: <platform_name>
    name: 'Living Room AC'
```

Replace `<platform_name>` by the name of one of the platforms available.

> [!NOTE]
> For platforms with a `model` option, please refer to the [supported Protocols page](https://github.com/crankyoldgit/IRremoteESP8266/blob/master/SupportedProtocols.md) ("A/C Model" column).

> [!WARNING]
> Only Arduino Framework is supported

### Common options

These options can be used with any platform :

- `debounce` (Optional, Time): Prevent quick commands to ben sent, effectively batching updates. For example `200ms`.
- other options of [climate_ir](https://esphome.io/components/climate/climate_ir.html) like `sensor` and `transmitter_id`.

## fujitsu

```yaml
climate:
  - platform: fujitsu
    model: XXXXXX
    name: 'Living Room AC'
```

#### Horizontal swing

Use this option to disable horizontal swing regardless of your remote (it is enabled for `ARRAH2E` and `ARJW2`). Set it to `false` if your unit uses one of these protocols but actually lacks horizontal swing.

```yaml
climate:
  - platform: fujitsu
    model: ARRAH2E
    horizontal_swing: false
    name: 'Living Room AC'
```

#### Control fan direction

You can call the `step_vertical()` and `step_horizontal()` (if supported) methods on the climate controller.

```yaml
button:
  - platform: template
    name: 'Step vertical'
    on_press:
      then:
        - lambda: |-
            id(my_climate).step_vertical();
```

#### Eco and Powerful (boost) modes

The Fujitsu IR protocol implements Eco and Powerful as toggle commands (no state bit), so the platform tracks the assumed state internally. They are exposed in two ways:

1. As HA presets (`Eco` and `Boost`) — switch them via the climate card's preset selector.
2. As lambda methods `toggle_econo()` / `toggle_powerful()` for advanced use:

```yaml
button:
  - platform: template
    name: 'Toggle Eco'
    on_press:
      then:
        - lambda: |-
            id(my_climate).toggle_econo();
```

> [!NOTE]
> Because there is no state feedback, toggling Eco or Powerful from the physical IR remote will desync the assumed state until the next ESPHome-initiated change. Both default to `off` on power-on, matching a fresh boot of the indoor unit.

## fujitsu-264

This platform implements the special Fujitsu protocol of the `AR-RLB2J` remote.

```yaml
climate:
  - platform: fujitsu_264
    name: 'Living Room AC'
```

#### Toggle powerful

You can call the `toggle_powerful()` methods on the climate controller.

```yaml
button:
  - platform: template
    name: 'Toggle powerful'
    on_press:
      then:
        - lambda: |-
            id(my_climate).toggle_powerful();
```

#### Set fan angle

You can call the `set_fan_angle()` method on the climate controller.

```yaml
button:
  - platform: template
    name: 'Set fan angle'
    on_press:
      then:
        - lambda: |-
            // Acceptable values are 1-7 and 15(means stay)
            id(my_climate).set_fan_angle(1);
```

## panasonic

```yaml
climate:
  - platform: panasonic
    model: XXXXXX
    name: 'Living Room AC'
```

## electra

Also known as Aux.

```yaml
climate:
  - platform: electra
    name: 'Living Room AC'
```

## samsung

```yaml
climate:
  - platform: samsung
    name: 'Living Room AC'
```

## sharp

```yaml
climate:
  - platform: sharp
    model: XXXXXX
    name: 'Living Room AC'
```

## mitsubishi

```yaml
climate:
  - platform: mitsubishi
    model: XXXXXX
    name: 'Living Room AC'
```

## Changelog

- **2026.12.28**: Add Samsung platform
- **2026.12.19**: Fix Mitsubishi build on ESPHome 2026.12
- **2026.07.19**: Add `debounce` option to all platforms
- **2026.06.06**: Add `horizontal_swing` to Fujitsu platform
- **2026.05.16**: Add Eco and Powerful presets to Fujitsu platform
- **2026.03.28**: Add Mitsubishi platform
- **2026.02.21**: Add Sharp platform
- **2026.02.19**: Use latest version of IRremoteESP8266
- **2025.07.28**: Add fujitsu-264 platform
- **2025.07.21**: Compatibility with ESPHome 2025.7
- **2025.07.07**: Add Electra platform
- **2025.07.06**: Add Panasonic platform
- **2025.06.04**: Add `step_vertical()` and `step_horizontal()` methods to Fujitsu platform
- **2025.05.22**: Compatibility with ESPHome 2025.5

## Contributors

<!-- readme: contributors -start -->
<table>
	<tbody>
		<tr>
            <td align="center">
                <a href="https://github.com/mistic100">
                    <img src="https://avatars.githubusercontent.com/u/41597?v=4" width="100;" alt="mistic100"/>
                    <br />
                    <sub><b>Damien Sorel</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/damiensorel-sglk">
                    <img src="https://avatars.githubusercontent.com/u/300380529?v=4" width="100;" alt="damiensorel-sglk"/>
                    <br />
                    <sub><b>damiensorel-sglk</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/gnoto">
                    <img src="https://avatars.githubusercontent.com/u/54668134?v=4" width="100;" alt="gnoto"/>
                    <br />
                    <sub><b>gnoto</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/hldh214">
                    <img src="https://avatars.githubusercontent.com/u/5501843?v=4" width="100;" alt="hldh214"/>
                    <br />
                    <sub><b>Jim Ryu</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/diredocks">
                    <img src="https://avatars.githubusercontent.com/u/26994007?v=4" width="100;" alt="diredocks"/>
                    <br />
                    <sub><b>dd</b></sub>
                </a>
            </td>
		</tr>
	<tbody>
</table>
<!-- readme: contributors -end -->
