# Smart-Heater-ASUTP (ZEBRA PRO EVO300)

### Autonomous Electric Heating System with Dynamic Power Management & Monitoring

An autonomous, distributed industrial-grade control system (ICS/ASUTP) for residential electric heating based on **ZEBRA PRO EVO300** heating elements.

## 🧠 Core Operation & Advanced Control Algorithm

The system relies on "Advance Predictive Shifting" and "Zero-Current Commutation" to prevent contact arcing and extend relay lifespans. It features a 3-stage protection architecture to handle inrush currents and link losses:
1. **Stage 1 (Predictive Intercept):** Prepares the circuit into a safe low-power state before the thermostat triggers.
2. **Stage 2 (Fail-Safe under Link Loss):** Manages timeouts and fallback states if network connection drops.
3. **Stage 3 (Zero-Current Commutation):** Executes step-by-step arc-free power adjustments with full local edge autonomy.

## 📐 Electrical Wiring & Topology Blueprints

The wiring topology prevents short circuits during dynamic series/parallel shifting for eco or rapid heating modes. You can find the full documentation and details in the referenced web document.

## 🔩 Hardware Specifications & Module Configuration

The entirely stationary control grid consists of heavy-duty relay commutator modules, local thermostats, and tracking independent loops.
- **Commutator (4CH Block):** Sonoff 4CH Pro R3 or Tuya WR3 boards with NT90TPNCE220CB (30/40A) relays in a COM-NO-NC cascade array for topology switching.
- **Climate Controller:** Tuya (v1/v3) & Beok Modbus DV313 Thermostats linked directly via custom tuya_uart / native modbus_controller ESPHome components.
- **Monitoring & Safety Loops:** Sonoff Dual R2 / Pow2 units running independent current sensing loops for continuous logging.
---

### Terminology (Project-Specific)
*   **"Cold State"**: All power relays on the switcher are OFF, the circuit is open, and there is no load on the heaters.
*   **"Relay Pre-Pull"**: The switcher mechanically closes one relay, but **no current flows** to the heaters (the main circuit remains intentionally open). This is a topology preparation step.
*   **"Heartbeat / Pulses"**: One‑second impulses sent by the thermostat. This is a “get ready” signal, not a heating command.
*   **"Trigger Point"**: Thermostat hysteresis activation (temperature drops below the threshold). This is the real heating start command.
*   **"Topology Commutation"**: Switching the heater connection scheme (series ⇄ parallel) via relay closure/opening. Must be completed **before** power is applied.

---

## Main Operation Algorithm (Normal Mode)

1.  **Idle Mode.**
    *   Temperature is within the hysteresis band (e.g., 19–21°C for a 20°C target).
    *   Thermostat is silent.
    *   Switcher holds all relays in the **"cold state"**. Circuit is open. No heating occurs.

2.  **Preparation Phase (“Heartbeat”, ~0.5°C before threshold).**
    *   As temperature approaches the lower hysteresis limit, the thermostat sends short **one‑second pulses**.
    *   The switcher detects the pulses and performs a **"pre‑pull of the first relay"**.
    *   **Critical:** At this stage, **no current is supplied** to the heaters. The circuit remains intentionally open. Purpose: prepare the topology, avoid inrush current and transients.

3.  **Trigger Point (Heating Start).**
    *   Temperature drops below the hysteresis threshold. Thermostat issues the start command.
    *   Switcher executes **topology commutation** (switches the heater connection scheme).
    *   Only after commutation is complete does the **"pre‑pulled" relay** close to allow power flow.
    *   A gradual power ramp‑up algorithm starts: every ~1 minute, the next stage (relay) is added until target power is reached.

---

## Link Loss Scenarios & Fail‑Safe

Switcher behavior depends on the phase when the link to the thermostat is lost.

| Phase When Link Is Lost | Switcher Action | Purpose |
| --- | --- | --- |
| **During Preparation Phase**<br>(pulses present, no start command yet) | Switcher **automatically releases** the "pre‑pulled" relay via internal logic. | Prevent uncontrolled heating. Circuit remains open. |
| **After Trigger Point Activation**<br>(gradual ramp‑up already started) | **No link required.** Switcher completes the ramp‑up procedure autonomously. | Guaranteed transition to operating mode even without communication. |
| **Complete Link Loss**<br>(thermostat not involved) | Thermostat operates autonomously by hysteresis. On trigger activation, heating runs **without gradual start** (direct full power). | Priority: prevent freezing. Smoothness is sacrificed to keep the space heated. |

---



## 📂 Repository Structure

The project follows a clean, modular structure matching your deployment files:
*   `./example_automationss_ha/`- Here example of heating automation that demonstrate how the system can be adjusted based on the season or the presence of people in an area, as well as how it recovers following a loss of connectivity or a power failure—this is the principle I use in my own setup.For a better understanding of certain entities—in this case, activation zones—here is a link: https://github.com/SergyiSviderskii/outdoor-lighting-false-trigger-protection/tree/main/home_assistant_automations_system_layer
*   `./components/my_components/tuya_uart/` — Custom low-level ESPHome external components tailored specifically for **Tuya Thermostats v1** over the UART bus.
*   `./device/` / Root — ESPHome `.yaml` configuration files for various hardware node types:
    *   `thermostat-electric-heating.yaml` — Primary climate management module interfacing with Tuya v1 thermostats.
    *   `switch-heater-four-sonoff-4x.yaml` — 4-channel power switching block configured for Sonoff 4CH Pro R3.
    *   `switch-heater-four-tuya-wr3-4x.yaml` — 4-channel power switching block configured for Tuya WR3 chips.
    *   `switch-heater-two.yaml` — 2-channel power switching block configured for Sonoff Dual R2.
    *   `monitor-heater.yaml` — Integration module for continuous power monitoring (Sonoff Pow lines).
*   `./` Root (UI Dashboards) — Pre-configured front-end interface cards (`Lovelace UI`) for managing climate and manual relay overrules (`lovelace_thermostat_....yaml`, `lovelace_switch.yaml`,'lovelace_monitor_heater.yaml').
*   `./` Root (Schematics) — Complete electrical engineering blueprints of the automation control board (`wiring-diagrams.drawio` and `wiring-diagrams.html` for interactive browser viewing).

---

## 📐 Hardware Specifications & Module Roles

The entire system is powered strictly by the **stationary mains grid**. Battery backup power has been completely removed from the architecture to maximize reliability and eliminate battery degradation risks in unheated environments.

### Operational Roles Matrix
*   **"Thermostat" Module (Tuya v1 + ESPHome):** The logical core of the climate control. It continuously processes temperature sensor data over a low-level local UART (v1) and generates impulse control commands.
*   **"4CH" Module (Commutator - Sonoff 4CH Pro / Tuya WR3):** Features heavy-duty NT90TPNCE220CB relays (30/40A) configured in a COM-NO-NC cascade array. It receives network impulses directly from the Thermostat and physically switches power channels, toggling the series/parallel topology for heating arrays T1-T4.
*   **"Dual R2" Modules (Sonoff Dual R2 / Pow2):** Kept completely independent from the core switching logic. Equipped with industrial NT90 relays and CT current sensors, they are used exclusively for power holding loops, current safety monitoring, and continuous energy consumption logging.

| Component / Configuration File | Executive Mechanism | Commutating Mode | Technological Task |
| :--- | :--- | :--- | :--- |
| **Sonoff 4CH Pro / Tuya WR3** | Heavy-duty NT90TPNCE220CB relays (30/40A) | COM-NO-NC cascade array | Toggling series/parallel topology for heating arrays T1-T4 |
| **Tuya v1 Thermostats** | `tuya_uart` component (ESPHome) | Low-level local UART (v1) | Local climate zones control with hardware fail-safe limits |
| **Sonoff Dual R2 / Pow2** | Industrial NT90 relays | Dry contact / CT current sensor | Power holding loops and continuous energy consumption logging |

---

## 🧠 Inter-Module Interaction & The 0.5°C Trigger

Communication between the **Thermostat** and the **4CH Commutator** is handled directly over the local network via ESPHome Native API / HTTP embedding. This completely bypasses the central Home Assistant server for core operations and eliminates network "ping-pong".

*   **The Trigger Point (0.5°C Advance):** The Thermostat tracks the temperature threshold based on the formula: `Trigger = Target Temperature + 0.5°C`.
*   **Pre-heating Impulse:** As soon as the temperature drops to this 0.5°C buffer zone, the Thermostat fires a direct local network impulse to the 4CH Commutator. The Commutator immediately engages the relays to start pre-heating the ZEBRA PRO panels. By the time the actual target temperature is reached, the heavy heating elements are already at full operating capacity, completely smoothing out thermal inertia.
*   **Network Watchdog (Heartbeat):** The Thermostat sends these impulses periodically. Since there is no battery backup, if the 4CH Commutator stops receiving this heartbeat (due to a local Wi-Fi drop), a local software watchdog trips. The Commutator instantly switches to the hardware Fail-Safe mode to prevent the facility from freezing.

---

## 🔒 Fail-Safe, Topology & Reliability Protocols

1.  **Fail-Safe Relay Topology:** The electrical wiring of the load contacts is designed around a "normally-closed" emergency loop principle. In the event of a total control electronics failure, module hang-up, or network blackout, the Commutator relays naturally fall back to the **Maximum Parallel Heating Mode**. This ensures the facility remains protected from freezing (anti-freeze) under any circumstances.
2.  **Short-Circuit Prevention:** The physical wiring topology of the series/parallel relay bridge inherently prevents phase-to-neutral short circuits, even in the event of an unexpected microcontroller logic failure or simultaneous relay engagement.
3.  **Availability Filtering:** All Home Assistant automation routines employ strict entity state checking to filter out `unavailable` and `unknown` statuses, preventing erratic behavior during network transitions or router reboots.
4.  **HA Protection Automation (Anti-Hang):** To prevent physical actuators from getting stuck in an active state, a strict safety automation is implemented in Home Assistant. It monitors the leading edge of the state transition (`to: active`). Continuous operation is strictly capped at **30 minutes**. If exceeded, the automation overrides the system and kills the power until manual inspection.

---

## 🚀 Deployment & Maintenance

*   **Initial Flashing:** All hardware modules (Sonoff, Tuya, generic ESP8266) are initially flashed "via wire" using a standard USB-to-TTL UART adapter in bootloader mode. Detailed pinout instructions can be found in the official ESPHome documentation.
*   **Firmware Updates:** Once connected to the local network, all future configuration adjustments and firmware upgrades are performed wirelessly over-the-air (**OTA** via the ESPHome Native API).
*   **Security & Secrets:** All sensitive variables, such as Wi-Fi credentials, AP BSSIDs, and OTA passwords, are isolated inside the `secrets.yaml` file and safely ignored by Git version tracking using `.gitignore` rules.
*   **System Environment (Windows Network Bridge):** To ensure reliable access to network shares and ASUTP logs from engineering workstations running Windows, a baseline fix is applied: unauthenticated guest access is enabled via registry (`LanmanWorkstation\AllowInsecureGuestAuth = 1`) combined with an automatic File Explorer cache flush to eliminate network folder freezing within the local automation subnet.

---
### Alternative: Remote Installation via GitHub Packages (No Manual File Copying)

Instead of manually copying folders to `/config/esphome/`, you can pull the configuration and custom component directly from this GitHub repository. 

Create a new device in ESPHome, make sure all required keys from `secrets.yaml` are added to your local `/config/esphome/secrets.yaml`, and paste the following configuration:

```yaml
# HY02B05 TUYA (tywe3s)) PROTOCOL VERSION 1

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.
substitutions:
  hostname: "thermostat-hy02b05-v1"       # device name 
  password_ota: ""                        # set the device profile via an over-the-air (OTA) firmware update  
  installation_area: "dom - ..."          # location zone 
  reload_config: "climate.dom_thermostat" # Name of an object in Home Assistant
  esphome_service: "switch_..."           # Host name of the switch that the thermostat will work with (example: switch_heater_two, switch_heater_four_sonoff_4x,
                                          # switch_heater_four_tuya_wr3_4x )

packages:
  thermostat_base:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/thermostats/general.yaml
      - device/common/function/thermostats/hy02b05_version_1.yaml
      - device/common/function/thermostats/hy02b05_version_1_and_3.yaml
    refresh: 1d                                                               # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# HY02B05 TUYA (tywe3s)) PROTOCOL VERSION 3

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.
substitutions:
  hostname: "thermostat-hy02b05-v3"       # device name 
  password_ota: ""                        # set the device profile via an over-the-air (OTA) firmware update  
  installation_area: "dom - ..."          # location zone 
  reload_config: "climate.dom_thermostat" # Name of an object in Home Assistant
  esphome_service: "switch_..."           # Host name of the switch that the thermostat will work with (example: switch_heater_two, switch_heater_four_sonoff_4x,
                                          # switch_heater_four_tuya_wr3_4x )

packages:
  thermostat_base:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/thermostats/general.yaml
      - device/common/function/thermostats/hy02b05_version_1_and_3.yaml
    refresh: 1d                                                               # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# Beok Modbus DV313 (ESPHome / Home Assistant)

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.
substitutions:
  hostname: "thermostat-beok-modbus-dv313"# device name 
  password_ota: ""                        # set the device profile via an over-the-air (OTA) firmware update  
  installation_area: "dom - ..."          # location zone 
  reload_config: "climate.dom_thermostat" # Name of an object in Home Assistant
  esphome_service: "switch_..."           # Host name of the switch that the thermostat will work with (example: switch_heater_two, switch_heater_four_sonoff_4x,
                                          # switch_heater_four_tuya_wr3_4x )

packages:
  thermostat_base:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/thermostats/general.yaml
      - device/common/function/thermostats/beok_modbus_dv313.yaml
    refresh: 1d                                                               # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# SWITCH SONOFF DUAL R2 V1.4 

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.
substitutions:
  hostname: "switch-heater-two"     # device name 
  password_ota: ""                  # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "house"        # location zone

packages:
  switch_heater_two:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/common/function/switch_heater/two/sonoff_dual_r2_v1_4-2x.yaml 
      - device/switch_heater/general.yaml
    refresh: 1d                                                                 # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# switch 4x sonoff esp8266

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.
substitutions:
  hostname: "switch-heater-four-sonoff-4x"     # device name 
  password_ota: ""                             # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "house"                   # location zone

packages:
  switch_heater_four_sonoff_4x:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/common/function/switch_heater/four/sonoff_4x.yaml 
      - device/common/function/switch_heater/four/general.yaml  
      - device/switch_heater/general.yaml 
    refresh: 1d                                                                 # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# switch 4x tuya wr3

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself. 
substitutions:
  hostname: "switch-heater-four-tuya-wr3-4x"   # device name 
  password_ota: ""                             # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "house"                   # location zone

packages:
  switch_heater_four_tuya_wr3_4x:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/common/function/switch_heater/four/tuya_wr3_4x.yaml 
      - device/common/function/switch_heater/four/general.yaml  
      - device/switch_heater/general.yaml 
    refresh: 1d                                                                 # Use 'never' to lock the version, or '1d' to check for updates daily
```
```yaml
# swith sonoff pow r2

# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself. 
substitutions:
  hostname: "monitor-heater"                                                    # device name
  password_ota: ""                                                              # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "house"                                                    # location zone
  current_max: "8"                                                              # strictly controlled monitor current
  timer_start: "30000ms"                                                        # This is a time setting used when multiple devices are involved, to ensure they do not all turn on at the same time.

packages:
  monitor_heater:
    url: https://github.com/SergyiSviderskii/Smart-Heater-ASUTP.git
    ref: main
    files:
      - device/common/function/monitors_sockets/esp8266/sonoff_pow_r2.yaml
      - device/common/function/monitors_sockets/esp8266/general.yaml  
      - device/common/function/monitors_sockets/general.yaml  
      - device/monitors_sockets/general.yaml 
    refresh: 1d                                                                 # Use 'never' to lock the version, or '1d' to check for updates daily
```
💡 **Note:** You can find the complete interactive wiring diagram in the root folder as `wiring-diagrams.html`. Simply download and open it in any web browser to view the full schematic.
### 📐 Interactive Wiring Diagrams
* 🌐 **[Open Interactive Wiring Diagram in Browser (HTML Preview)](https://htmlpreview.github.io/?https://github.com/SergyiSviderskii/Smart-Heater-ASUTP/blob/main/wiring-diagrams.html)**
* ✏️ **[Open Editable Schematic in diagrams.net (.drawio)](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FSergyiSviderskii%2FSmart-Heater-ASUTP%2Fmain%2Fwiring-diagrams.drawio)**


---

### Note on Configuration & Flashing

The configuration of the header files and the firmware flashing process are identical across all my repositories. You can find a detailed step-by-step guide in my [Thermostat Repository](https://github.com/SergyiSviderskii/esphome-thermostats-tuya-hy02b05-v1-v3_beok-modbus-dv313).

Additionally, hardware connection and flashing details for all devices listed here can be found in the official [ESPHome Documentation](https://esphome.io). All device names provided correspond to the actual manufacturer model names.

> **OTA Password Note:** To ensure over-the-air (OTA) updates work properly, note that the OTA password setting (`password_ota`) is enabled (uncommented) by default in the configuration file. If you prefer not to use it, simply comment it out. I keep this feature active as a useful carryover from earlier ESPHome versions—it provides an extra layer of safety to prevent accidentally flashing the wrong firmware when managing multiple identical devices in the same home.

## Acknowledgments

* **Architecture & Testing:** All protocol reverse-engineering, hardware integration, and real-world testing were performed by the author.
* **AI Development Assistance:** AI assistants (Google Gemini, Yandex Alice) were used as supporting tools for C++/YAML code refactoring, debugging, and documentation drafting.


