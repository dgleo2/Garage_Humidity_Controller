# Garage Humidity Controller

Home Assistant blueprint to control an air exchanger in a garage using:

- Outdoor vs indoor temperature comparison
- Humidity high/low thresholds
- Rapid humidity rise detection

## Blueprint file

- `blueprints/automation/dgleo2/air_exchanger_temp_humidity.yaml`

## Setup

1. In Home Assistant, create a **Derivative Helper** from your garage humidity sensor (units `%/min`).
2. Import this blueprint file.
3. Create an automation from the blueprint and select:
   - air exchanger entity (`switch` or `fan`)
   - outdoor temperature sensor
   - one or more indoor temperature sensors
   - humidity sensor
   - humidity derivative sensor
4. Tune thresholds:
   - Outdoor temp enable (default 15°C)
   - Humidity low/high (hysteresis band)
   - Rapid rise threshold (%/min)
