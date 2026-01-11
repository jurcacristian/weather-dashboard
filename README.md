# E-Paper Weather Station with Buienradar

A battery-powered e-paper weather display using ESPHome and Home Assistant with Buienradar integration (Dutch weather service).

![Weather Station](./images/dashboard-preview.jpg)

## Features

- **7.5" E-Paper Display** - Low power consumption, excellent readability
- **Current Weather** - Temperature, humidity, pressure, wind, visibility
- **Rain Forecast** - Next 2-hour precipitation with start/end times from Buienradar API
- **5-Day Forecast** - Daily high/low temperatures and rain chances
- **Smart Power Management** - Deep sleep schedule for extended battery life (~40-50 days)
- **Fully Configurable** - All settings via Home Assistant and ESPHome

## Hardware Requirements

| Component | Description |
|-----------|-------------|
| **MCU** | Seeed XIAO ESP32-C3 |
| **Display** | Waveshare 7.5" E-Paper V2 (800x480, B/W) |
| **Battery** | 2000mAh Li-ion (optional, USB powered also supported) |
| **Enclosure** | 3D printed case (178 x 131 x 19 mm) - prebuilt by Seeed |

### Supported Hardware

- [Waveshare E-Paper ESP32 Driver Board](https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board)
- [Waveshare 7.5" E-Paper HAT](https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT_Manual)
- [Seeed XIAO ESP32-C3](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/)
- [Seeed XIAO ESP32-C3](https://wiki.seeedstudio.com/xiao_075inch_epaper_panel/)

## Software Requirements

- **Home Assistant** (2024.x or newer recommended)
- **ESPHome** (2024.x or newer)
- **Buienradar Integration** (built into Home Assistant)

## Installation

### Step 1: Set Up Buienradar Integration in Home Assistant

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for "Buienradar" and add it
3. Configure with your location (latitude/longitude)
4. Enable the following entities:
   - `sensor.condition`
   - `sensor.feel_temperature`
   - `sensor.ground_temperature`
   - `sensor.pressure`
   - `sensor.visibility`
   - `sensor.humidity`
   - `sensor.wind_speed`
   - `sensor.wind_direction`
   - `sensor.wind_force_1d`
   - `sensor.precipitation_intensity`
   - `sensor.precipitation_forecast_total`
   - `sensor.temperature_1d` through `sensor.temperature_5d`
   - `sensor.minimum_temperature_1d` through `sensor.minimum_temperature_5d`
   - `sensor.condition_1d` through `sensor.condition_5d`
   - `sensor.full_condition` and `sensor.full_condition_1d`
   - `sensor.rainchance_1d` through `sensor.rainchance_5d`
   - `sensor.sunchance_1d` through `sensor.sunchance_5d`

### Step 2: Configure Home Assistant Secrets

Add the following to your Home Assistant `secrets.yaml` (usually in `/config/secrets.yaml`):

```yaml
# Buienradar Weather Station secrets
# Get your coordinates from Google Maps or any GPS app
# Example bellow is for Amsterdam, this only works for NL or BE.
buienradar_latitude: "52.37"
buienradar_longitude: "4.29"
```

### Step 3: Configure Home Assistant

1. Copy the content from `homeassistant/configuration.yaml` to your Home Assistant configuration
2. Check configuration: **Developer Tools → YAML → Check Configuration**
3. Restart Home Assistant

### Step 4: Verify Sensors

Run this template in **Developer Tools → Template** to verify everything works:

```jinja2
{{ states('sensor.buienradar_display') }}
current_temperature: {{ state_attr('sensor.buienradar_display', 'current_temperature') }}
condition: {{ state_attr('sensor.buienradar_display', 'condition') }}
rain_next: {{ state_attr('sensor.buienradar_display', 'rain_next') }}
day1_name: {{ state_attr('sensor.buienradar_display', 'day1_name') }}
```

### Step 5: Configure ESPHome Secrets

Add the following to your ESPHome `secrets.yaml` (usually in `/config/esphome/secrets.yaml`):

```yaml
# WiFi credentials
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"

# ESPHome API encryption key
# Generate a new one with: openssl rand -base64 32
api_encryption: "YOUR_API_ENCRYPTION_KEY_BASE64"

# OTA (Over-The-Air) update password
# Generate a new one with: openssl rand -hex 16
ota_password: "YOUR_OTA_PASSWORD_HEX"

# Network configuration (static IP for faster connection)
static_ip: "192.168.1.100"
gateway: "192.168.1.1"
subnet: "255.255.255.0"
dns1: "192.168.1.1"
```

### Step 6: Flash ESPHome

1. Install ESPHome add-on in Home Assistant
2. Create a new device and copy `esphome/weather-station.yaml`
3. Flash via USB for the first time
4. Subsequent updates can be done wirelessly (OTA)

## Configuration Files

```
├── homeassistant/
│   └── configuration.yaml    # Home Assistant config (add to your existing)
├── esphome/
│   └── weather-station.yaml  # ESPHome device configuration
├── images/
│   └── dashboard-preview.jpg # Add your photo here
└── README.md
```

## Display Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌─────────────┐                    ┌─────────────────────────────┐ │
│  │             │                    │ Condition:    cloudy        │ │
│  │    5°       │                    │ Feels Like:   2.1°C         │ │
│  │             │                    │ Ground:       3.2°C         │ │
│  └─────────────┘                    │ Pressure:     1012 hPa      │ │
│                                     │ Visibility:   25.8 km       │ │
│  Precip Now: 0.0 mm/h               │ Humidity:     89%           │ │
│  Precip 2hr: 0.0 mm                 │ Wind:         13.7 km/h     │ │
│  Rain Next: No rain in next 2hrs    │ Wind Force:   3 Bft         │ │
│                                     │ Wind Dir:     ZZW           │ │
│  Tomorrow (Fri)                     │ Wind Brng:    195°          │ │
│  Heavily clouded with rain          └─────────────────────────────┘ │
│  Temp: 2°C  Low: 0°C                                                │
│  Rain: 90%  Sun: 10%                   Sat    Sun    Mon    Tue     │
│                                       3°/0°  3°/5° -6°/-3° 0°/-10°  │
│                                        90%    70%    10%    50%     │
├─────────────────────────────────────────────────────────────────────┤
│                                            Updated: 08/01 17:30     │
└─────────────────────────────────────────────────────────────────────┘
```

## Power Management

The device uses an intelligent sleep schedule to maximize battery life:

| Time Period | Update Frequency | Purpose |
|-------------|------------------|---------|
| 07:30 - 09:00 | Every 15 minutes | Morning rush - frequent updates |
| 09:00 - 23:00 | Every hour | Daytime - hourly updates |
| 23:00 - 07:30 | Deep sleep | Night - no updates, maximum power saving |

### Estimated Battery Life

- **2000mAh battery**: ~40-50 days with the default schedule
- **Continuous deep sleep**: ~3 months (manufacturer spec)

### Power Optimizations Applied

- CPU frequency reduced to 80MHz
- WiFi power save mode: HIGH
- WiFi TX power: 10dB (reduce if signal is strong)
- UART logging disabled
- Static IP (faster connection)
- Fast connect (skips WiFi scan)

## Customization

### Adjusting the Schedule

Edit the `enter_sleep` script in `weather-station.yaml`:

```yaml
# Change morning rush window (currently 7:30-9:00)
if (current_minutes >= 450 && current_minutes < 540) {  # 450 = 7:30, 540 = 9:00
  sleep_minutes = 15;  # Update every 15 minutes
}

# Change daytime window (currently 9:00-23:00)  
else if (current_minutes >= 540 && current_minutes < 1380) {  # 540 = 9:00, 1380 = 23:00
  sleep_minutes = 60;  # Update every hour
}
```

### Adjusting WiFi Power

If you have connection issues, increase TX power:

```yaml
wifi:
  output_power: 15dB  # Default is 10dB, max is 20dB
```

### Display Adjustments

Font sizes and positions can be adjusted in the `display:` lambda section.

## Troubleshooting

### Disabling Power Management for Debugging

If you need to debug or make frequent changes, disable the aggressive power management by modifying `weather-station.yaml`:

**1. Remove or comment out the on_boot sleep script:**
```yaml
esphome:
  name: weather-station
  friendly_name: Weather Station
  # Comment out or remove the on_boot section:
  # on_boot:
  #   priority: -100
  #   then:
  #     - wait_until:
  #         ...
  #     - script.execute: enter_sleep
```

**2. Enable regular display updates:**
```yaml
display:
  - platform: waveshare_epaper
    # ... other settings ...
    update_interval: 60s  # Change from 'never' to a time interval
```

**3. Re-enable UART logging:**
```yaml
logger:
  level: DEBUG  # Change from INFO to DEBUG for more details
  # Remove or comment out: baud_rate: 0
```

**4. Reduce WiFi power saving:**
```yaml
wifi:
  power_save_mode: LIGHT  # Change from HIGH to LIGHT
  output_power: 17dB      # Increase from 10dB
```

**5. Remove or comment out the deep_sleep and script sections entirely.**

After debugging, remember to restore these settings to preserve battery life!

### Device won't connect

- Check WiFi credentials in secrets.yaml
- Verify static IP is not in use by another device
- Try increasing `output_power` to 15dB or 20dB
- Ensure Home Assistant API is accessible

### Display shows old data

- Check if Home Assistant is running
- Verify Buienradar integration is working
- Check ESPHome logs for connection errors

### Rain forecast shows "No data"

- Verify Buienradar REST API is accessible
- Check your coordinates in secrets.yaml
- Test the API URL in a browser:
  ```
  https://gpsgadget.buienradar.nl/data/raintext?lat=YOUR_LAT&lon=YOUR_LON
  ```

### Device keeps rebooting

- Check power supply (needs stable 3.3-5V)
- Verify battery is charged
- Check for WiFi timeout issues

### Can't flash OTA (Over-The-Air)

- Device might be in deep sleep - wait for next wake cycle or power cycle
- If debugging, disable power management first (see above)
- Use USB flashing as fallback

## API Reference

### Buienradar Rain Forecast API

The device uses the Buienradar precipitation API:

```
https://gpsgadget.buienradar.nl/data/raintext?lat=LATITUDE&lon=LONGITUDE
```

Response format:
```
000|16:05   # intensity|time
077|16:10   # 000 = no rain, higher = more intense
130|16:15
...
```

Updates every 5 minutes with 2-hour forecast.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- [Buienradar](https://www.buienradar.nl/) - Weather data provider
- [ESPHome](https://esphome.io/) - ESP32 firmware framework
- [Home Assistant](https://www.home-assistant.io/) - Home automation platform
- [Waveshare](https://www.waveshare.com/) - E-paper display manufacturer
- [Seeed Studio](https://www.seeedstudio.com/) - XIAO ESP32-C3 manufacturer

## Support

If you find this project helpful, consider:
- ⭐ Starring the repository
- 🐛 Reporting issues
- 💡 Suggesting improvements
