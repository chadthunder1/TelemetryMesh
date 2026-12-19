# 📡 ESP32 Telemetry Mesh using ESP-NOW

A lightweight wireless telemetry system built using **ESP32** boards and the **ESP-NOW** communication protocol. Multiple ESP32 slave nodes collect environmental sensor data and transmit it wirelessly to a central ESP32 master node.

Each slave currently measures **temperature and humidity using a DHT22 sensor**, displays its local status on a **16×2 I²C LCD**, and sends telemetry packets to the master at regular intervals.

---

## 🚀 Features

- 📡 Wireless communication using **ESP-NOW**

- 🌡️ Temperature monitoring using **DHT22**

- 💧 Humidity monitoring

- 🖥️ Local telemetry display using a **16×2 I²C LCD**

- 🔗 Support for multiple slave nodes

- 📦 Structured telemetry packets

- 🕒 Timestamp included with every transmission

- ✅ Sensor validity checking

- 💓 Master heartbeat monitoring

- 📊 JSON-formatted serial output for dashboard integration

- 🔧 Easily extendable for additional sensors

---

## 🏗️ System Architecture

```text
 ┌─────────────────┐
 │   Slave Node 1  │
 │ ESP32 + DHT22   │
 │ + I2C LCD       │
 └────────┬────────┘
          │
          │ ESP-NOW
          │
 ┌────────▼────────┐
 │                 │
 │   ESP32 Master  │──── USB Serial ────► PC / Dashboard
 │                 │
 └────────▲────────┘
          │
          │ ESP-NOW
          │
 ┌────────┴────────┐
 │   Slave Node 2  │
 │ ESP32 + DHT22   │
 │ + I2C LCD       │
 └─────────────────┘
```

Additional slave nodes can be added by assigning each node a unique ID.

---

## 📂 Repository Structure

```text
.
├── Master_ESP32/
│   └── Master_ESP32.ino
│
├── Slave_ESP32/
│   └── Slave_ESP32.ino
│
├── telemetry_mesh/
│   └── dashboard.py
│
└── .vscode/
    ├── launch.json
    ├── settings.json
    └── revise.c
```

### `Master_ESP32`

Contains the firmware for the central ESP32 master.

The master:

- Initializes ESP-NOW

- Receives telemetry from slave nodes

- Tracks active nodes

- Stores the latest telemetry packet from each node

- Outputs received data as JSON through Serial

- Generates a heartbeat every 5 seconds

### `Slave_ESP32`

Contains the firmware for each sensor node.

Each slave:

- Reads temperature and humidity from a DHT22

- Displays telemetry on a 16×2 LCD

- Creates a structured telemetry packet

- Sends the packet to the master through ESP-NOW

- Reports sensor errors if readings are invalid

### `telemetry_mesh`

Reserved for the Python-based telemetry dashboard.

---

## 🧰 Hardware Requirements

For the **master node**:

- 1× ESP32 development board

For each **slave node**:

- 1× ESP32 development board

- 1× DHT22 temperature and humidity sensor

- 1× 16×2 LCD with I²C module

- Jumper wires

- Breadboard / suitable prototype hardware

- USB/power supply

---

## 🔌 Slave Node Connections

### DHT22

| DHT22 | ESP32 |
| - | - |
| VCC | 3.3V |
| DATA | GPIO 4 |
| GND | GND |

### I²C LCD

| LCD | ESP32 |
| - | - |
| VCC | Appropriate supply |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

The firmware currently expects the LCD at I²C address:

```cpp
0x27
```

---

## 📦 Required Arduino Libraries

Install the following libraries before compiling the slave firmware:

- `WiFi`

- `esp_now`

- `Wire`

- `LiquidCrystal_I2C`

- `DHT`

`WiFi`, `ESP-NOW`, and `Wire` are normally provided with the ESP32 Arduino core.

---

## ⚙️ Setup

### 1. Upload the Master Firmware

Open:

```text
Master_ESP32/Master_ESP32.ino
```

Select your ESP32 board and upload the program.

Open the Serial Monitor at:

```text
115200 baud
```

When the master boots, it prints its Wi-Fi MAC address in JSON format:

```json
{"event":"mac","addr":"XX:XX:XX:XX:XX:XX"}
```

Copy this MAC address.

---

### 2. Configure a Slave

Open:

```text
Slave_ESP32/Slave_ESP32.ino
```

Set a unique slave ID:

```cpp
#define SLAVE_ID 2
```

Each slave should use a different ID.

The master currently supports node IDs from:

```text
1 – 9
```

---

### 3. Configure the Master MAC Address

Convert the master's MAC address into byte format and update:

```cpp
uint8_t masterMAC[] = {
    0xXX, 0xXX, 0xXX,
    0xXX, 0xXX, 0xXX
};
```

in `Slave_ESP32.ino`.

---

### 4. Upload the Slave Firmware

Connect the DHT22 and LCD, then upload the slave firmware.

After initialization, the LCD should display:

```text
Node 2 Ready
Waiting DHT22
```

The slave then starts sending readings approximately every **2 seconds**.

---

## 📡 Telemetry Packet

Both the master and slave use the same packet structure:

```cpp
typedef struct SensorPacket {
    uint8_t  nodeID;
    float    temperature;
    float    humidity;
    float    extra;
    uint32_t timestamp;
    bool     valid;
} SensorPacket;
```

The `extra` field is currently unused and can be extended to support additional sensors.

---

## 📊 Serial Output

When the master receives a valid telemetry packet, it outputs JSON similar to:

```json
{
  "node": 2,
  "temp": 28.50,
  "hum": 62.00,
  "extra": 0.00,
  "valid": true,
  "ms": 12450
}
```

This makes the system suitable for integration with:

- Python dashboards

- Data logging applications

- IoT gateways

- Web dashboards

- Databases

- Cloud telemetry platforms

---

## 💓 Master Heartbeat

The master generates a heartbeat every **5 seconds**.

Example:

```json
{
  "event": "heartbeat",
  "uptime_s": 120,
  "active_nodes": [1, 2, 3]
}
```

This can be used to monitor the telemetry network and determine which nodes have communicated with the master.

---

## 🖥️ LCD Output

During normal operation, a slave displays information similar to:

```text
T:28.5C H:62%
N:2 |OK| 00042s
```

If the DHT22 reading fails:

```text
Sensor Error!
N:2 |ERR|00042s
```

---

## 🔄 Data Flow

```text
DHT22
  │
  ▼
ESP32 Slave
  │
  ├──► I2C LCD
  │
  └──► SensorPacket
          │
          ▼
       ESP-NOW
          │
          ▼
     ESP32 Master
          │
          ▼
       USB Serial
          │
          ▼
   PC / Dashboard
```

---

## 🔮 Future Improvements

Possible extensions include:

- Complete the Python telemetry dashboard

- Real-time graphs for temperature and humidity

- CSV/database data logging

- Node timeout and offline detection

- Additional environmental sensors

- Web-based monitoring dashboard

- MQTT/cloud integration

- ESP-NOW encryption

- Bidirectional master-to-slave commands

- Battery-level monitoring

- Larger telemetry mesh deployments

---

## 🛠️ Technologies Used

\
\
\


---

## 📌 Current Status

The repository currently contains working firmware for the **ESP32 master and DHT22 slave nodes**.

The `dashboard.py` file is currently empty and reserved for future development of the PC-side telemetry dashboard.

---

## 👨‍💻 Author

**Narayan Aravind**

B.Tech Electronics & Telecommunication Engineering\
KIIT University

Interested in **Embedded Systems, IoT and Robotics**.

---

## 📄 License

This project is intended for educational and experimental purposes. Add an appropriate open-source license if you plan to distribute or reuse the project publicly.

---

⭐ If you find this project useful, consider starring the repository!
