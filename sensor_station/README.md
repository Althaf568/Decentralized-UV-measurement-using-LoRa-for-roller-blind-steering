# Sensor Pi - LoRa UV Monitoring System

Production-ready modular code for Raspberry Pi sensor station.

## Architecture

The code is organized into separate modules following clean architecture principles:

### Modules

1. **protocol.py** - Communication protocol (JSON + CRC32)
   - Packet types enumeration
   - ConfigData dataclass
   - Packet encoding/decoding with CRC validation
   - Matches Central Pi protocol exactly

2. **lora_driver.py** - LoRa radio interface
   - RFM95W initialization with retry logic
   - Send/receive operations
   - ACK/NACK handling with retries
   - Hardware abstraction layer

3. **backend_sensor.py** - UV sensor backend
   - ADS1115 ADC initialization
   - Voltage reading from GUVA-S12SD
   - Offset correction
   - Low-pass filtering (exponential)
   - UV index conversion and validation

4. **main.py** - Main application controller
   - System initialization
   - CONFIG packet handling (boot + runtime)
   - UV reading and transmission loop
   - Error handling and LED control
   - Main operational logic

## Hardware Configuration

- **Raspberry Pi**: Any model with 40-pin header
- **LoRa Module**: RFM95W (868 MHz EU)
  - CS: GPIO 25
  - RESET: GPIO 24
  - SPI: MOSI/MISO/SCK
- **ADC**: ADS1115 (I²C on SCL/SDA)
  - Channel A0 for UV sensor
- **UV Sensor**: GUVA-S12SD (analog output)
- **Status LED**: GPIO 17

## Installation

```bash
# Install required libraries
pip3 install adafruit-circuitpython-rfm9x adafruit-circuitpython-ads1x15

# Make main.py executable
chmod +x main.py
```

## Usage

```bash
# Run sensor station
python3 main.py

# Or as executable
./main.py
```

## Protocol Specification

### Packet Format
```json
{
  "data": {
    "type": "PACKET_TYPE",
    "payload": { ... }
  },
  "crc": 1234567890
}
```

### Packet Types

1. **UV_DATA** (Sensor → Central)
   ```json
   {
     "sensor_id": "sensor1",
     "uv_index": 5.32,
     "timestamp": 1700000000
   }
   ```

2. **UV_ACK** (Central → Sensor)
   - Confirms UV packet received correctly

3. **UV_NACK** (Central → Sensor)
   - Signals problem with UV packet

4. **CONFIG** (Central → Sensor)
   ```json
   {
     "time_interval_s": 5.0,
     "uv_threshold": 6.0,
     "offset_corr_v": 0.0,
     "smoothing_alpha": 0.3,
     "max_retries": 3
   }
   ```

5. **CONFIG_ACK** (Sensor → Central)
   - Confirms CONFIG received and applied

6. **CONFIG_NACK** (Sensor → Central)
   - CONFIG validation failed

7. **ERROR** (Sensor → Central)
   ```json
   {
     "sensor_id": "sensor1",
     "error_code": "UV_INVALID",
     "message": "Error description",
     "timestamp": 1700000000
   }
   ```

## Operation Flow

### Boot Sequence
1. Initialize LED (GPIO 17)
2. Initialize LoRa radio (5 retry attempts)
3. Initialize ADC/UV sensor
4. Wait for CONFIG packet (60s timeout, 3 attempts)
5. Apply configuration and send CONFIG_ACK
6. Enter main loop

### Main Loop
1. Poll for CONFIG updates (non-blocking)
2. Read UV sensor (ADC → offset correction → filter → validate)
3. If invalid: send ERROR packet, blink LED
4. If valid: send UV_DATA packet with ACK retry logic
5. Sleep until next interval (while polling for CONFIG)

### Error Handling

**Critical Errors** (enter error state):
- `LORA_INIT_FAIL` - LoRa initialization failed
- `ADC_INIT_FAIL` - UV sensor initialization failed
- `CONFIG_NOT_RECEIVED` - No CONFIG after boot attempts

**Recoverable Errors** (logged, continue operation):
- `UV_INVALID` - Invalid UV reading
- `NO_ACK` - UV packet not acknowledged

**LED Patterns**:
- Normal: Steady ON
- Error: Fast blinking (0.2s rate)
- Critical: Continuous blinking

## Configuration Parameters

- `time_interval_s`: Measurement interval (seconds)
- `uv_threshold`: UV index threshold (not used by sensor)
- `offset_corr_v`: Voltage offset correction (volts)
- `smoothing_alpha`: Low-pass filter factor (0-1, higher = less smoothing)
- `max_retries`: Maximum transmission retry attempts

## Logging

Logs written to:
- `/var/log/sensor_station.log` - General operation log
- `/var/log/sensor_station_errors.log` - Error events only

## Features

 Modular, clean architecture  
 Protocol matches Central Pi exactly  
 CRC32 validation on all packets  
 Boot-time CONFIG wait with timeout  
 Runtime CONFIG updates (dynamic reconfiguration)  
 ACK/NACK with automatic retries  
 UV validation (range, jump detection)  
 Offset correction & low-pass filtering  
 LED status indication  
 Comprehensive error handling  
 Persistent error logging  
 Thread-safe configuration updates  

## Dependencies

- Python 3.7+
- adafruit-circuitpython-rfm9x
- adafruit-circuitpython-ads1x15
- RPi.GPIO (usually pre-installed)

## License

Production code for UV monitoring system.
