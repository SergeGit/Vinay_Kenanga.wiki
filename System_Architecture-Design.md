# AUV System Architecture Document

**Project Name:** Autonomous Underwater Vehicle (Hobby-Scale AUV)  
**Version:** 1.0  
**Date:** November 12, 2025  
**Status:** Draft

---

## 1. Document Overview

### 1.1 Purpose
This document defines the high-level system architecture for the 1.7m AUV, including subsystem decomposition, interfaces, data flows, and technology decisions. It serves as the technical blueprint for all development agents.

### 1.2 Scope
This architecture covers:
- Physical system decomposition
- Electrical and power architecture
- Software and control architecture
- Communication architecture
- Data flow and interfaces between subsystems

### 1.3 Related Documents
- Mission Statement & System Requirements Document v1.0
- Interface Control Documents (ICDs) - TBD
- Component Selection Reports - TBD

---

## 2. System-Level Architecture

### 2.1 Top-Level System Diagram

```mermaid
graph TB
    subgraph "AUV System"
        Mission[Mission Planning & UI]
        
        subgraph "Onboard Systems"
            HighLevel[High-Level Controller<br/>Raspberry Pi]
            LowLevel[Low-Level Controller<br/>Arduino/STM32]
            
            subgraph "Sensing"
                GPS[GPS Module]
                IMU[IMU/Compass]
                Depth[Depth Sensor]
                Voltage[Voltage/Current Sensors]
            end
            
            subgraph "Actuation"
                MainThrust[Main Thruster]
                YawThrust[Yaw Thrusters]
                Buoyancy[Buoyancy System<br/>Piston/Bladder]
            end
            
            subgraph "Power"
                Battery[Battery Pack<br/>4S LiPo]
                BMS[Battery Management]
                PowerDist[Power Distribution]
            end
            
            subgraph "Communication"
                RF[RF Transceiver<br/>433MHz/900MHz]
                Beacon[Acoustic Beacon]
            end
            
            Storage[Data Logger<br/>SD Card]
        end
        
        Remote[Ground Station<br/>Remote Control]
    end
    
    Mission <-->|Mission Upload| Remote
    Remote <-->|RF Link| RF
    RF <--> HighLevel
    
    HighLevel <-->|Serial/I2C| LowLevel
    HighLevel <--> GPS
    HighLevel <--> Storage
    
    LowLevel <--> IMU
    LowLevel <--> Depth
    LowLevel <--> Voltage
    LowLevel -->|PWM| MainThrust
    LowLevel -->|PWM| YawThrust
    LowLevel -->|PWM/Serial| Buoyancy
    
    Battery --> BMS
    BMS --> PowerDist
    PowerDist --> HighLevel
    PowerDist --> LowLevel
    PowerDist --> MainThrust
    PowerDist --> YawThrust
    PowerDist --> Buoyancy
    PowerDist --> GPS
    PowerDist --> RF
    
    Beacon -.->|Passive| External[External Receiver]
    
    style Mission fill:#e1f5ff
    style Remote fill:#e1f5ff
    style HighLevel fill:#ffe1e1
    style LowLevel fill:#ffe1e1
    style Battery fill:#fff4e1
    style PowerDist fill:#fff4e1
```

### 2.2 System Hierarchy

```mermaid
graph TD
    AUV[AUV System]
    
    AUV --> Structure[Structural Subsystem]
    AUV --> Electrical[Electrical Subsystem]
    AUV --> Propulsion[Propulsion Subsystem]
    AUV --> Control[Control Subsystem]
    AUV --> Navigation[Navigation Subsystem]
    AUV --> Comm[Communication Subsystem]
    AUV --> Power[Power Subsystem]
    
    Structure --> Hull[Pressure Hull]
    Structure --> Frame[Frame & Mounts]
    Structure --> BuoyFoam[Buoyancy Foam]
    Structure --> BallastSys[Ballast System]
    
    Electrical --> MainComp[Main Computer]
    Electrical --> ControlComp[Control Computer]
    Electrical --> PowerBoard[Power Distribution]
    Electrical --> Wiring[Wiring Harness]
    
    Propulsion --> MainProp[Main Thruster]
    Propulsion --> LatProp[Lateral Thrusters]
    Propulsion --> Buoy[Active Buoyancy]
    
    Control --> AttCtrl[Attitude Control]
    Control --> DepthCtrl[Depth Control]
    Control --> SpeedCtrl[Speed Control]
    
    Navigation --> PosSys[Position System]
    Navigation --> Orient[Orientation System]
    Navigation --> WP[Waypoint Logic]
    
    Comm --> RFComm[RF Communication]
    Comm --> Telemetry[Telemetry]
    Comm --> BeaconSys[Acoustic Beacon]
    
    Power --> Batt[Battery Pack]
    Power --> BMSS[BMS]
    Power --> Converters[DC-DC Converters]
    
    style AUV fill:#4a90e2
    style Structure fill:#7ed321
    style Electrical fill:#f5a623
    style Propulsion fill:#bd10e0
    style Control fill:#50e3c2
    style Navigation fill:#b8e986
    style Comm fill:#4a90e2
    style Power fill:#f8e71c
```

---

## 3. Physical Architecture

### 3.1 Vehicle Configuration

```mermaid
graph LR
    subgraph "Vehicle Layout - Side View"
        A[Nose Cone<br/>GPS Antenna] --> B[Forward Bay<br/>Electronics]
        B --> C[Mid Bay<br/>Battery]
        C --> D[Aft Bay<br/>Buoyancy System]
        D --> E[Tail Section<br/>Main Thruster]
    end
    
    subgraph "Cross Section"
        F[Yaw Thruster L]
        G[Hull Center]
        H[Yaw Thruster R]
        
        F --- G
        G --- H
    end
```

### 3.2 Major Components

| Component | Location | Purpose | Requirements |
|-----------|----------|---------|--------------|
| Nose Cone | Forward | Hydrodynamics, GPS antenna mount | Streamlined, watertight |
| Electronics Bay | Forward | Computers, sensors, comm | Pressure-rated, accessible |
| Battery Bay | Center | Main battery pack | Center of mass, thermal management |
| Buoyancy System | Aft | Active depth control | Volume for piston/bladder |
| Main Thruster | Tail | Forward propulsion | Aligned with CoM |
| Lateral Thrusters | Mid-section | Yaw control | Symmetric placement |

### 3.3 Center of Mass & Buoyancy

```mermaid
graph TB
    subgraph "Stability Analysis"
        A[Center of Buoyancy - CB]
        B[Center of Mass - CoM]
        C[Center of Pressure - CP]
        
        A -.->|Vertical offset| B
        B -.->|Metacentric height| C
    end
    
    Note1[Target: CoM below CB<br/>for positive stability]
    Note2[Trim: CoM centered<br/>longitudinally]
```

**Design Targets:**
- CoM-CB vertical separation: 20-50mm (CoM below CB)
- Longitudinal CoM position: 40-45% of vehicle length from nose
- Roll/pitch moment of inertia: Minimize through compact design

---

## 4. Electrical Architecture

### 4.1 Power Distribution

```mermaid
graph TD
    Battery[Battery Pack<br/>14.8V 4S LiPo<br/>10-20Ah] --> BMS[Battery Management<br/>System]
    
    BMS --> Switch[Main Power Switch<br/>+ Fuse 40A]
    
    Switch --> PowerDist[Power Distribution Board]
    
    PowerDist -->|14.8V 30A| Thruster1[Main Thruster ESC]
    PowerDist -->|14.8V 10A ea| Thruster2[Yaw Thruster ESCs]
    PowerDist -->|14.8V 5A| BuoyESC[Buoyancy Motor]
    
    PowerDist --> Buck1[Buck Converter<br/>12V 3A]
    PowerDist --> Buck2[Buck Converter<br/>5V 5A]
    
    Buck1 -->|12V| RF[RF Module]
    Buck1 -->|12V| Beacon[Acoustic Beacon]
    
    Buck2 -->|5V| RasPi[Raspberry Pi]
    Buck2 -->|5V| Arduino[Arduino/STM32]
    Buck2 -->|5V| GPS[GPS Module]
    
    Arduino -->|3.3V Reg| IMU[IMU]
    Arduino -->|3.3V Reg| DepthSensor[Depth Sensor]
    
    PowerDist --> Shunt[Current Shunt<br/>Sensor]
    Shunt --> Arduino
    
    style Battery fill:#fff4e1
    style PowerDist fill:#ffe1e1
    style Buck1 fill:#e1f5ff
    style Buck2 fill:#e1f5ff
```

### 4.2 Power Budget

| Subsystem | Component | Voltage | Current (Avg) | Current (Peak) | Power |
|-----------|-----------|---------|---------------|----------------|-------|
| Propulsion | Main Thruster | 14.8V | 5A | 15A | 74W / 222W |
| Propulsion | Yaw Thrusters (2x) | 14.8V | 2A ea | 6A ea | 59W / 178W |
| Propulsion | Buoyancy Motor | 14.8V | 1A | 3A | 15W / 44W |
| Computing | Raspberry Pi 4 | 5V | 1.5A | 2A | 7.5W / 10W |
| Computing | Arduino/STM32 | 5V | 0.2A | 0.5A | 1W / 2.5W |
| Sensors | GPS Module | 5V | 0.1A | 0.15A | 0.5W / 0.75W |
| Sensors | IMU | 3.3V | 0.015A | 0.02A | 0.05W / 0.07W |
| Sensors | Depth Sensor | 3.3V | 0.01A | 0.015A | 0.03W / 0.05W |
| Comm | RF Transceiver | 12V | 0.15A | 0.5A | 1.8W / 6W |
| Safety | Acoustic Beacon | 12V | 0.05A | 0.1A | 0.6W / 1.2W |
| **TOTAL** | | | **~10A** | **~27A** | **~160W** / **~465W** |

**Battery Sizing:**
- Continuous power draw: ~160W → 10.8A @ 14.8V
- Target endurance: 30 minutes minimum
- Required capacity: 10.8A × 0.5h = 5.4Ah minimum
- Recommended: 10-15Ah (safety margin + peak loads)
- Selected: 4S 10Ah LiPo → ~37 minutes runtime

---

## 5. Software Architecture

### 5.1 Software Stack Overview

```mermaid
graph TB
    subgraph "High-Level Controller - Raspberry Pi"
        UI[User Interface<br/>Mission Manager]
        Nav[Navigation Module<br/>GPS/IMU Fusion]
        Mission[Mission Planner<br/>Waypoint Logic]
        Logger[Data Logger]
        CommMgr[Communication Manager]
        
        UI --> Mission
        Mission --> Nav
        Nav --> CommMgr
        CommMgr --> Logger
    end
    
    subgraph "Communication Layer"
        Serial[Serial Protocol<br/>JSON/MAVLink]
    end
    
    subgraph "Low-Level Controller - Arduino"
        StateEst[State Estimator<br/>Sensor Fusion]
        DepthCtrl[Depth Controller<br/>PID]
        AttCtrl[Attitude Controller<br/>PID/Cascaded]
        ActMgr[Actuator Manager<br/>PWM Output]
        SafetyMon[Safety Monitor]
        
        StateEst --> DepthCtrl
        StateEst --> AttCtrl
        DepthCtrl --> ActMgr
        AttCtrl --> ActMgr
        SafetyMon -.->|Override| ActMgr
    end
    
    CommMgr <-->|Commands & Telemetry| Serial
    Serial <-->|Setpoints & Status| StateEst
    
    ActMgr --> Thrusters[Thrusters<br/>ESCs]
    ActMgr --> Buoy[Buoyancy<br/>System]
    
    style UI fill:#e1f5ff
    style Mission fill:#e1f5ff
    style Nav fill:#b8e986
    style DepthCtrl fill:#50e3c2
    style AttCtrl fill:#50e3c2
    style SafetyMon fill:#ff6b6b
```

### 5.2 Control Loop Architecture

```mermaid
graph LR
    subgraph "100 Hz Loop - Arduino"
        Sensors1[Read Sensors<br/>IMU, Depth]
        Filter1[Sensor Filtering<br/>Complementary]
        Control1[PID Controllers<br/>Depth, Attitude]
        Output1[PWM Output<br/>to ESCs]
        
        Sensors1 --> Filter1
        Filter1 --> Control1
        Control1 --> Output1
    end
    
    subgraph "10 Hz Loop - Raspberry Pi"
        GPS2[Read GPS]
        Fusion2[Position Fusion<br/>EKF/Complementary]
        WPLogic[Waypoint Logic]
        Setpoint2[Send Setpoints]
        
        GPS2 --> Fusion2
        Fusion2 --> WPLogic
        WPLogic --> Setpoint2
    end
    
    subgraph "1 Hz Loop - Raspberry Pi"
        Telemetry3[Package Telemetry]
        Transmit3[Transmit RF]
        Log3[Write to SD]
        
        Telemetry3 --> Transmit3
        Telemetry3 --> Log3
    end
    
    Setpoint2 -.->|Serial| Control1
    Filter1 -.->|Status| Fusion2
    
    style Sensors1 fill:#ffe1e1
    style Control1 fill:#50e3c2
    style Fusion2 fill:#b8e986
    style Log3 fill:#e1f5ff
```

### 5.3 Software Components

| Component | Platform | Language | Purpose | Update Rate |
|-----------|----------|----------|---------|-------------|
| Mission Planner | Raspberry Pi | Python | Waypoint management, high-level decisions | 10 Hz |
| Navigation Fusion | Raspberry Pi | Python | GPS/IMU/Dead reckoning fusion | 10 Hz |
| Communication Manager | Raspberry Pi | Python | RF link, telemetry, logging | 1-10 Hz |
| Sensor Fusion | Arduino | C++ | IMU/Depth filtering | 100 Hz |
| Depth Controller | Arduino | C++ | PID depth control | 100 Hz |
| Attitude Controller | Arduino | C++ | Heading/Roll/Pitch control | 100 Hz |
| Actuator Manager | Arduino | C++ | Thruster mixing, PWM output | 100 Hz |
| Safety Monitor | Arduino | C++ | Watchdog, failsafe logic | 100 Hz |

---

## 6. Communication Architecture

### 6.1 Communication Layers

```mermaid
graph TD
    subgraph "Ground Station"
        GS_UI[User Interface<br/>Mission Planning]
        GS_Radio[RF Transceiver]
    end
    
    subgraph "AUV - Surface Communication"
        AUV_Radio[RF Transceiver<br/>433/900 MHz]
        RasPi[Raspberry Pi<br/>High-Level Control]
    end
    
    subgraph "AUV - Internal Communication"
        RasPi <-->|UART/Serial<br/>115200 baud| Arduino[Arduino<br/>Low-Level Control]
        Arduino <-->|I2C| IMU[IMU]
        Arduino <-->|I2C| Depth[Depth Sensor]
        Arduino <-->|UART| GPS[GPS Module]
        Arduino -->|PWM| ESCs[ESC Controllers]
    end
    
    subgraph "Emergency Communication"
        Beacon[Acoustic Beacon<br/>37.5 kHz]
        Receiver[Handheld Receiver]
    end
    
    GS_UI <--> GS_Radio
    GS_Radio <-->|RF Link<br/>Max 1km| AUV_Radio
    AUV_Radio <--> RasPi
    
    Beacon -.->|Ping| Receiver
    
    style GS_UI fill:#e1f5ff
    style AUV_Radio fill:#4a90e2
    style Beacon fill:#ff6b6b
```

### 6.2 Message Protocol

**High-Level (Raspberry Pi ↔ Ground Station):**
- Protocol: Custom JSON or MAVLink-lite
- Transport: RF Serial @ 9600-57600 baud
- Update Rate: 1 Hz telemetry, 10 Hz commands

**Low-Level (Arduino ↔ Raspberry Pi):**
- Protocol: Custom binary or ASCII with checksums
- Transport: UART @ 115200 baud
- Update Rate: 10 Hz commands, 10 Hz status

**Message Types:**
```
Telemetry (AUV → Ground):
- Position (lat, lon, heading)
- Depth, roll, pitch
- Battery voltage, current
- Mission status, current waypoint
- System health flags

Commands (Ground → AUV):
- Mission upload (waypoints)
- Mode change (RC/Auto/RTH)
- Parameter updates
- Emergency stop

Internal (Pi → Arduino):
- Desired depth, heading, speed
- Mode changes
- Calibration commands

Internal (Arduino → Pi):
- Raw sensor data
- Control outputs
- Error/warning flags
```

---

## 7. Control Architecture

### 7.1 Control System Hierarchy

```mermaid
graph TD
    Mission[Mission Controller<br/>Waypoint Logic] -->|Target Position| Guidance[Guidance Controller<br/>Path Following]
    
    Guidance -->|Desired Heading| HeadingCtrl[Heading Controller<br/>PID]
    Guidance -->|Desired Speed| SpeedCtrl[Speed Controller<br/>PI]
    
    User[User Input<br/>RC Override] -.->|Manual Mode| HeadingCtrl
    User -.->|Manual Mode| SpeedCtrl
    User -.->|Manual Mode| DepthCtrl
    
    DepthTarget[Depth Setpoint] --> DepthCtrl[Depth Controller<br/>PID]
    
    HeadingCtrl --> Mixer[Control Mixer<br/>Thrust Allocation]
    SpeedCtrl --> Mixer
    DepthCtrl --> BuoyCtrl[Buoyancy Actuator]
    
    Mixer --> MainThruster[Main Thruster<br/>PWM]
    Mixer --> YawThrusters[Yaw Thrusters<br/>Differential]
    
    IMU[IMU<br/>Gyro, Accel, Mag] --> StateEst[State Estimator]
    DepthSensor[Depth Sensor] --> StateEst
    GPS[GPS] --> StateEst
    
    StateEst --> HeadingCtrl
    StateEst --> SpeedCtrl
    StateEst --> DepthCtrl
    StateEst --> Guidance
    
    style Mission fill:#e1f5ff
    style HeadingCtrl fill:#50e3c2
    style SpeedCtrl fill:#50e3c2
    style DepthCtrl fill:#50e3c2
    style StateEst fill:#b8e986
    style User fill:#ffe1e1
```

### 7.2 Controller Specifications

| Controller | Type | Inputs | Outputs | Update Rate | Tuning Params |
|------------|------|--------|---------|-------------|---------------|
| Depth | PID | Depth error | Buoyancy command | 100 Hz | Kp, Ki, Kd |
| Heading | PID + FF | Heading error, turn rate | Yaw thrust diff | 100 Hz | Kp, Ki, Kd, Kff |
| Speed | PI | Speed error | Main thrust | 50 Hz | Kp, Ki |
| Roll/Pitch | PD (optional) | Attitude error | Lateral adjust | 100 Hz | Kp, Kd |

### 7.3 Operating Modes

```mermaid
stateDiagram-v2
    [*] --> Standby
    Standby --> RC_Control: User Enable
    Standby --> Auto_Mission: Mission Start
    
    RC_Control --> Standby: Disarm
    RC_Control --> Auto_Mission: Mode Switch
    
    Auto_Mission --> RC_Control: User Override
    Auto_Mission --> Return_Home: Battery Low / Mission Complete
    Auto_Mission --> Emergency_Surface: Fault Detected
    
    Return_Home --> Standby: Reached Home
    Return_Home --> Emergency_Surface: Critical Fault
    
    Emergency_Surface --> Standby: Surface Reached + Reset
    
    Emergency_Surface --> [*]
    Standby --> [*]
```

**Mode Descriptions:**
- **Standby:** Motors disabled, telemetry active, awaiting commands
- **RC Control:** Direct user control of heading, speed, depth
- **Auto Mission:** Autonomous waypoint navigation
- **Return Home:** Navigate to launch point, surface, loiter
- **Emergency Surface:** Maximum buoyancy, surface ASAP

---

## 8. Navigation Architecture

### 8.1 Navigation Data Flow

```mermaid
graph TB
    subgraph "Surface Navigation - GPS Available"
        GPS1[GPS Position<br/>Lat, Lon]
        IMU1[IMU Heading]
        Fusion1[Complementary Filter<br/>or EKF]
        
        GPS1 --> Fusion1
        IMU1 --> Fusion1
        Fusion1 --> PosEst1[Position Estimate<br/>High Accuracy]
    end
    
    subgraph "Submerged Navigation - Dead Reckoning"
        IMU2[IMU Heading & Gyro]
        Speed2[Speed Estimate<br/>from Thruster Model]
        Depth2[Depth Sensor]
        DR[Dead Reckoning<br/>Integration]
        
        IMU2 --> DR
        Speed2 --> DR
        Depth2 --> DR
        DR --> PosEst2[Position Estimate<br/>Drift Accumulation]
    end
    
    subgraph "Waypoint Navigation"
        PosEst1 --> WPCalc[Waypoint Logic<br/>Distance & Bearing]
        PosEst2 --> WPCalc
        
        WPTarget[Target Waypoint] --> WPCalc
        WPCalc --> GuidCmd[Guidance Commands<br/>Desired Heading]
    end
    
    SurfaceCheck{Surfaced?}
    SurfaceCheck -->|Yes| GPS1
    SurfaceCheck -->|No| IMU2
    
    style GPS1 fill:#b8e986
    style DR fill:#ffe1e1
    style WPCalc fill:#e1f5ff
```

### 8.2 Navigation Modes & Accuracy

| Mode | Positioning Method | Accuracy | Update Rate | Notes |
|------|-------------------|----------|-------------|-------|
| Surface GPS | GPS + IMU fusion | ±2-5m | 1-10 Hz | Primary mode for waypoint nav |
| Submerged DR | IMU + speed estimate | ±10m + 5% distance | 10 Hz | Drift increases with time |
| Surface Fix | GPS lock acquisition | ±2-5m | On surfacing | Resets accumulated drift |
| Emergency | Last known + IMU heading | ±50m+ | 10 Hz | Degraded mode, RTH only |

---

## 9. Key Design Decisions & Rationale

### 9.1 Architecture Decisions

| Decision | Options Considered | Selected | Rationale |
|----------|-------------------|----------|-----------|
| Computing Architecture | Single board vs Dual computer | **Dual (Pi + Arduino)** | Separation of real-time control (Arduino) and high-level logic (Pi) |
| Control Loop Platform | All on Pi vs All on Arduino | **Split: Pi=Nav, Arduino=Control** | Hard real-time needed for control, flexibility for navigation |
| Communication Protocol | MAVLink vs Custom | **Custom lightweight** | Simpler for initial development, lower overhead |
| Power Distribution | Centralized board vs Distributed | **Centralized PDB** | Easier debugging, single point monitoring |
| Buoyancy Control | Static trim vs Active | **Active (piston/bladder)** | Required for depth control per requirements |
| Thruster Config | Single main + fins vs Multi-thruster | **Single main + 2 yaw** | Simplicity, lower power, adequate control |
| Navigation Sensor | GPS only vs GPS+IMU | **GPS+IMU fusion** | Better accuracy, dead reckoning capability |
| Data Logging | Real-time stream vs Onboard | **Onboard with optional stream** | Reliability, post-mission analysis |

### 9.2 Technology Choices

**Computing:**
- **Raspberry Pi 4 (2-4GB):** High-level control, sufficient processing, good Python support
- **Arduino Mega 2560 or STM32F4:** Real-time control, 100Hz capable, extensive libraries

**Sensors:**
- **GPS:** U-blox NEO-M8N or similar (5Hz, UART)
- **IMU:** BNO055 or MPU9250 (9-DOF, I2C, onboard fusion)
- **Depth:** MS5837 or similar (I2C, 30 bar rating)
- **Voltage/Current:** INA219 or hall-effect sensor

**Actuators:**
- **Thrusters:** T200 or similar ROV thrusters (reversible, 12-16V)
- **ESCs:** BlueRobotics Basic ESC or equivalent (PWM, bidirectional)
- **Buoyancy:** Linear actuator or peristaltic pump + bladder

**Communication:**
- **RF Link:** HC-12 (433MHz) or RFD900 (900MHz) for longer range
- **Telemetry Rate:** 1 Hz sufficient for monitoring, 10 Hz for active control

---

## 10. Interface Definitions

### 10.1 Key Interfaces Summary

```mermaid
graph LR
    Mech[Mechanical Interfaces] --> Hull[Hull Penetrations<br/>Cable Glands]
    Mech --> Mounts[Thruster Mounts<br/>Sensor Mounts]
    
    Elec[Electrical Interfaces] --> Power[Power Bus<br/>14.8V, 5V, 3.3V]
    Elec --> Signal[Signal Protocols<br/>UART, I2C, PWM]
    
    Soft[Software Interfaces] --> Proto[Message Protocols<br/>JSON, Binary]
    Soft --> Data[Data Structures<br/>State, Commands]
    
    Test[Test Interfaces] --> Diag[Diagnostic Port<br/>USB Serial]
    Test --> Manual[Manual Override<br/>RC Input]
```

**Detailed ICDs to be created:**
- ICD-001: Raspberry Pi ↔ Arduino Communication
- ICD-002: Arduino ↔ Sensor Suite
- ICD-003: Ground Station ↔ AUV RF Link
- ICD-004: Power Distribution Specifications
- ICD-005: Mechanical Mounting Interfaces

---

## 11. Simulation & Testing Strategy

### 11.1 Simulation Architecture

```mermaid
graph TB
    subgraph "Digital Twin - MATLAB/Simulink"
        Physics[6-DOF Dynamics<br/>Hydrodynamics]
        Sensors[Sensor Models<br/>Noise, Delays]
        Control[Control Algorithms<br/>PID, State Est]
        
        Physics --> Sensors
        Sensors --> Control
        Control --> Physics
    end
    
    subgraph "Hardware-in-Loop (HIL)"
        RealHW[Real Arduino<br/>Firmware]
        SimPlant[Simulated Vehicle<br/>& Environment]
        
        RealHW <--> SimPlant
    end
    
    subgraph "Software-in-Loop (SIL)"
        SimFW[Simulated Firmware]
        SimPlant2[Simulated Vehicle]
        
        SimFW <--> SimPlant2
    end
    
    Physics -.->|Model Export| SimPlant
    Control -.->|Code Export| RealHW
    Control -.->|Code Export| SimFW
    
    style Physics fill:#b8e986
    style RealHW fill:#ffe1e1
    style SimFW fill:#e1f5ff
```

### 11.2 Validation Levels

1. **Component Level:** Individual sensor/actuator bench tests
2. **Subsystem Level:** Control loops in simulation (SIL)
3. **Integration Level:** Hardware-in-loop testing (HIL)
4. **System Level:** Pool testing (controlled environment)
5. **Operational Level:** Field testing (mission scenarios)

---

## 12. Safety Architecture

### 12.1 Safety Systems

```mermaid
graph TD
    subgraph "Safety Monitoring"
        Watch[Watchdog Timer]
        BattMon[Battery Monitor]
        LeakDet[Leak Detector]
        CommLoss[Comm Loss Timer]
        DepthLimit[Depth Limit Check]
    end
    
    subgraph "Safety Actions"
        KillMotors[Kill All Motors]
        MaxBuoy[Max Buoyancy]
        Surface[Emergency Surface]
        Beacon[Activate Beacon]
    end
    
    Watch -->|Timeout| KillMotors
    BattMon -->|Critical Low| Surface
    LeakDet -->|Water Detected| Surface
    CommLoss -->|exceed 60s| Surface
    DepthLimit -->|Exceeded| MaxBuoy
    
    KillMotors --> MaxBuoy
    MaxBuoy --> Surface
    Surface --> Beacon
    
    style Watch fill:#ff6b6b
    style LeakDet fill:#ff6b6b
    style Surface fill:#ffe1e1
```

### 12.2 Fault Handling

| Fault Condition | Detection | Response | Recovery |
|----------------|-----------|----------|----------|
| Battery Critical (<20%) | Voltage monitor | Surface, RTH | Manual recharge |
| Communication Loss (>60s) | Timeout counter | Surface, loiter | Wait for reconnect |
| Depth Limit Exceeded | Depth sensor | Emergency surface | Manual reset |
| IMU Failure | Data validation | Hold heading, surface | Manual reset |
| GPS Loss (expected subsea) | Fix status | Switch to DR mode | Auto when surfaced |
| Leak Detected | Water sensor | Emergency surface | Manual repair |
| Motor Failure | Current monitor | Adjust control, surface | Manual repair |
| Software Watchdog | Watchdog timer | Reset controller | Automatic |

---

## 13. Development Roadmap Alignment

### 13.1 Architecture Evolution by Phase

```mermaid
gantt
    title AUV Development Phases & Architecture Validation
    dateFormat  YYYY-MM-DD
    section Phase 1: Design
    Requirements Definition           :done, p1a, 2025-11-12, 2w
    Architecture Design              :active, p1b, 2025-11-26, 3w
    Component Selection              :p1c, 2025-12-17, 2w
    
    section Phase 2: Simulation
    Physics Model Development        :p2a, 2025-12-31, 3w
    Control Algorithm Development    :p2b, 2026-01-21, 3w
    Digital Twin Integration         :p2c, 2026-02-11, 2w
    
    section Phase 3: Build
    Mechanical Fabrication           :p3a, 2026-02-25, 4w
    Electrical Assembly              :p3b, 2026-03-11, 3w
    Software Integration             :p3c, 2026-03-25, 3w
    
    section Phase 4: Test
    Bench Testing                    :p4a, 2026-04-15, 2w
    Pool Testing                     :p4b, 2026-04-29, 2w
    Field Testing                    :p4c, 2026-05-13, 3w
```

### 13.2 Architecture Validation Milestones

| Phase | Milestone | Architecture Elements Validated | Success Criteria |
|-------|-----------|--------------------------------|------------------|
| Phase 1 | Architecture Review | All subsystems defined, interfaces specified | Design review approval |
| Phase 2 | SIL Validation | Control algorithms, navigation logic | Waypoint nav in simulation |
| Phase 2 | HIL Validation | Control firmware, sensor integration | Closed-loop control on bench |
| Phase 3 | Integration Test | Power system, communication links | All subsystems powered and communicating |
| Phase 4 | Pool Test | Full system, depth control | Depth hold ±0.5m for 5 min |
| Phase 4 | Field Test | Autonomous navigation | Complete 3-waypoint mission |

---

## 14. Configuration Management

### 14.1 Version Control Strategy

```mermaid
graph LR
    subgraph "Hardware Versions"
        HW1[Hull Design v1.x]
        HW2[Electronics v1.x]
        HW3[Integration v1.x]
    end
    
    subgraph "Software Versions"
        SW1[Arduino FW v1.x]
        SW2[RasPi SW v1.x]
        SW3[Ground Station v1.x]
    end
    
    subgraph "System Releases"
        SYS1[System Config v1.0]
        SYS2[System Config v1.1]
        SYS3[System Config v2.0]
    end
    
    HW1 --> SYS1
    HW2 --> SYS1
    SW1 --> SYS1
    SW2 --> SYS1
    
    HW1 --> SYS2
    HW2 --> SYS2
    SW1 --> SYS2
    SW2 --> SYS2
    
    HW3 --> SYS3
    HW2 --> SYS3
    SW1 --> SYS3
    SW3 --> SYS3
    
    style SYS1 fill:#e1f5ff
    style SYS2 fill:#e1f5ff
    style SYS3 fill:#b8e986
```

### 14.2 Configuration Items

| Item | Repository | Versioning Scheme | Change Control |
|------|------------|-------------------|----------------|
| Requirements Document | Git repo `/docs` | Semantic (1.0, 1.1, 2.0) | Mission Architect approval |
| Architecture Document | Git repo `/docs` | Semantic | Architecture review |
| CAD Models | Git repo `/mechanical` or CAD cloud | Major.Minor | Structural Agent + review |
| Schematics & PCB | Git repo `/electrical` | Major.Minor | Electrical Agent + review |
| Arduino Firmware | Git repo `/firmware/arduino` | Semantic + git tags | Testing validation |
| RasPi Software | Git repo `/software/raspi` | Semantic + git tags | Testing validation |
| Simulation Models | Git repo `/simulation` | Major.Minor | Control Agent validation |
| Test Procedures | Git repo `/testing` | Major.Minor | Testing Agent |
| Mission Configurations | Git repo `/missions` | Dated (YYYY-MM-DD) | Mission Architect |

### 14.3 System Configuration Baselines

**Baseline 1.0 (Prototype):**
- Hull: v1.0 (basic cylinder, manual trim)
- Electronics: v1.0 (breadboard integration)
- Firmware: v1.0 (basic depth/heading hold)
- Software: v1.0 (manual RC control)
- Target: Pool testing, operator supervised

**Baseline 2.0 (Autonomous):**
- Hull: v1.1 (refined trim, active buoyancy)
- Electronics: v1.1 (PCB power distribution)
- Firmware: v2.0 (full state estimation, PID tuning)
- Software: v2.0 (waypoint navigation, GPS fusion)
- Target: Field testing, autonomous missions

---

## 15. Risk Mitigation in Architecture

### 15.1 Technical Risk Assessment

```mermaid
graph TD
    subgraph "High Risk Areas"
        R1[Waterproofing Failure]
        R2[Buoyancy Control Instability]
        R3[Communication Range]
        R4[Battery Endurance]
    end
    
    subgraph "Mitigation Strategies"
        M1[Pressure Testing + Redundant Seals]
        M2[Extensive Simulation + Pool Testing]
        M3[High-power RF + Surface Protocol]
        M4[Conservative Power Budget + Monitoring]
    end
    
    R1 --> M1
    R2 --> M2
    R3 --> M3
    R4 --> M4
    
    M1 --> V1[Validation: Depth Test]
    M2 --> V2[Validation: Controlled Dive]
    M3 --> V3[Validation: Range Test]
    M4 --> V4[Validation: Endurance Run]
    
    style R1 fill:#ff6b6b
    style R2 fill:#ff6b6b
    style V1 fill:#b8e986
    style V2 fill:#b8e986
```

### 15.2 Architecture Risk Mitigation

| Risk | Impact | Probability | Mitigation Strategy | Architecture Feature |
|------|--------|-------------|---------------------|---------------------|
| Hull leak | High | Medium | Pressure test, redundant seals, leak detector | Electronics bay separation |
| IMU drift | Medium | High | Sensor fusion, GPS resets, calibration | Hybrid navigation system |
| Thruster failure | High | Low | Conservative loading, current monitoring | Degraded mode operation |
| Battery depletion | High | Medium | Power monitoring, early RTH, conservative budget | Tiered warning system |
| Software crash | Medium | Medium | Watchdog timer, failsafe defaults | Independent safety monitor |
| GPS loss subsea | Low | High | Dead reckoning, IMU backup | Expected behavior, not fault |
| RF link loss | Medium | Medium | Autonomous RTH, surface protocol | Timeout-based failsafe |
| Uncontrolled dive | High | Low | Depth limit, emergency buoyancy | Hardware failsafe buoyancy |

---

## 16. Future Architecture Extensions

### 16.1 Potential Enhancements (Post v2.0)

```mermaid
graph TB
    Current[Current Architecture<br/>v2.0]
    
    Current --> Adv1[Advanced Navigation<br/>DVL, USBL]
    Current --> Adv2[Camera System<br/>Vision, Streaming]
    Current --> Adv3[Manipulator<br/>Sample Collection]
    Current --> Adv4[Multi-Vehicle<br/>Swarm Coordination]
    Current --> Adv5[AI/ML<br/>Adaptive Control]
    
    Adv1 --> Sys3[System v3.0<br/>Scientific Platform]
    Adv2 --> Sys3
    Adv3 --> Sys3
    
    Adv4 --> Sys4[System v4.0<br/>Multi-Agent System]
    Adv5 --> Sys4
    
    style Current fill:#e1f5ff
    style Sys3 fill:#b8e986
    style Sys4 fill:#fff4e1
```

### 16.2 Expansion Considerations

**Hardware Expansion:**
- Additional sensor bay for DVL (Doppler Velocity Log)
- Camera dome integration (forward-looking)
- Payload bay for environmental sensors
- Higher capacity battery bay

**Software Expansion:**
- ROS 2 migration for better modularity
- Machine learning for current compensation
- Computer vision for object tracking
- Multi-vehicle coordination protocols

**Communication Expansion:**
- Acoustic modem for underwater comms
- Satellite link for long-range missions
- Real-time video streaming
- Mesh networking for vehicle swarms

---

## 17. Agent Collaboration Map

### 17.1 Architecture Dependencies

```mermaid
graph TB
    MA[Mission Architect<br/>This Document]
    
    MA -->|Requirements| SA[Structural Agent]
    MA -->|Requirements| EA[Electrical Agent]
    MA -->|Requirements| CA[Control Agent]
    MA -->|Requirements| NA[Navigation Agent]
    
    SA -->|Hull Geometry| CA
    SA -->|Mass Properties| CA
    SA -->|Component Layout| EA
    
    EA -->|Power Budget| SA
    EA -->|Interface Specs| EmA[Embedded Agent]
    
    CA -->|Control Gains| EmA
    CA -->|Actuator Specs| SA
    
    NA -->|Sensor Specs| EA
    NA -->|Navigation Logic| EmA
    
    EmA -->|Integration Results| DT[Digital Twin Agent]
    CA -->|Models| DT
    NA -->|Algorithms| DT
    
    DT -->|Validation| TA[Testing Agent]
    
    TA -->|Feedback| MA
    TA -->|Tuning Data| CA
    TA -->|Performance Data| NA
    
    style MA fill:#4a90e2
    style DT fill:#b8e986
    style TA fill:#f5a623
```

### 17.2 Information Flow Schedule

**Weekly Sync (All Agents):**
- Architecture updates and decisions
- Interface changes and impacts
- Risk identification and mitigation
- Schedule and milestone tracking

**Phase Gate Reviews:**
- **PDR (Preliminary Design Review):** Architecture finalized, subsystem concepts approved
- **CDR (Critical Design Review):** Detailed designs complete, interfaces locked
- **TRR (Test Readiness Review):** Integration complete, test plan approved
- **ORR (Operational Readiness Review):** Field test validation, mission approval

---

## 18. Appendices

### 18.1 Acronyms and Abbreviations

| Acronym | Definition |
|---------|------------|
| AUV | Autonomous Underwater Vehicle |
| BMS | Battery Management System |
| CoM | Center of Mass |
| CB | Center of Buoyancy |
| DOF | Degrees of Freedom |
| DR | Dead Reckoning |
| DVL | Doppler Velocity Log |
| EKF | Extended Kalman Filter |
| ESC | Electronic Speed Controller |
| GPS | Global Positioning System |
| HIL | Hardware-in-Loop |
| ICD | Interface Control Document |
| IMU | Inertial Measurement Unit |
| LiPo | Lithium Polymer (battery) |
| PCB | Printed Circuit Board |
| PID | Proportional-Integral-Derivative (controller) |
| PWM | Pulse Width Modulation |
| RF | Radio Frequency |
| ROV | Remotely Operated Vehicle |
| RTH | Return to Home |
| SIL | Software-in-Loop |
| UART | Universal Asynchronous Receiver-Transmitter |
| USBL | Ultra-Short Baseline (acoustic positioning) |

### 18.2 Reference Documents

- System Requirements Document v1.0
- Thruster Specification Sheets (T200 or equivalent)
- Raspberry Pi 4 Technical Documentation
- Arduino Mega 2560 / STM32F4 Reference Manual
- IMU Sensor Datasheets (BNO055, MPU9250)
- Pressure Sensor Datasheet (MS5837)
- Battery Specifications (LiPo safety and performance)

### 18.3 Tools and Standards

**Design Tools:**
- CAD: Fusion 360 / SolidWorks / Onshape
- Simulation: MATLAB/Simulink R2023+ or Python + control libraries
- Electrical: KiCad / Eagle for schematics
- Version Control: Git + GitHub/GitLab

**Standards and Best Practices:**
- Marine vehicle safety guidelines
- LiPo battery handling and storage (FAA guidelines)
- Waterproofing standards (IP68 minimum)
- Software coding standards (PEP 8 for Python, Google style for C++)

---

## 19. Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Mission Architect | | | |
| Lead Engineer | | | |
| Structural Agent Lead | | | |
| Electrical Agent Lead | | | |
| Control Agent Lead | | | |
| Safety Officer | | | |

---

## 20. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-12 | Mission Architect | Initial architecture document |
| | | | Complete system decomposition |
| | | | All diagrams and interface definitions |

---

**Document Status:** Draft - Ready for Review  
**Next Review Date:** TBD (After component selection phase)  
**Document Owner:** Mission Architect

**Notes:**
- This architecture is designed to be modular and iterative
- Early phases focus on core navigation and control
- Advanced features deferred to future versions
- All agents should reference this document for interface specifications
- Changes to interfaces require architecture review and approval