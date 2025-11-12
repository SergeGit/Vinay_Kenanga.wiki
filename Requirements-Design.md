# AUV Mission Statement & System Requirements Document

**Project Name:** Autonomous Underwater Vehicle (Hobby-Scale AUV)  
**Version:** 1.0  
**Date:** November 12, 2025  
**Status:** Draft

---

## 1. Mission Statement

### 1.1 Project Vision
Develop a 1.7-meter hobby-scale Autonomous Underwater Vehicle (AUV) capable of autonomous waypoint navigation and remote control operation for educational purposes, field research support, and technology demonstration.

### 1.2 Primary Objectives
- Demonstrate autonomous underwater navigation using GPS/IMU sensor fusion
- Achieve stable depth and attitude control through dynamic buoyancy systems
- Enable flexible mission planning through waypoint-based navigation
- Provide both autonomous and manual remote control modes
- Create a platform for iterative learning and subsystem experimentation

### 1.3 Success Criteria
The project will be considered successful when the AUV can:
1. Execute a pre-programmed mission with at least 3 waypoints autonomously
2. Maintain depth control within ±0.5m of target depth
3. Navigate to waypoints within 5m accuracy (GPS-enabled surface operation)
4. Operate for minimum 30 minutes on a single battery charge
5. Return to launch point autonomously after mission completion

---

## 2. Operating Envelope

### 2.1 Physical Environment
| Parameter | Specification |
|-----------|---------------|
| Maximum Operating Depth | 10 meters |
| Target Operating Depth | 0-5 meters |
| Water Conditions | Calm to moderate (wave height <0.5m) |
| Water Type | Fresh or salt water |
| Temperature Range | 5°C to 30°C |
| Operating Locations | Lakes, harbors, protected coastal areas |

### 2.2 Performance Envelope
| Parameter | Minimum | Target | Maximum |
|-----------|---------|--------|---------|
| Speed | 0.5 m/s | 1.0 m/s | 2.0 m/s |
| Endurance | 20 min | 30 min | 45 min |
| Range (single mission) | 500 m | 1000 m | 1500 m |
| Waypoint Accuracy (surface) | ±10 m | ±5 m | ±2 m |
| Depth Control Accuracy | ±1.0 m | ±0.5 m | ±0.2 m |
| Heading Control | ±10° | ±5° | ±2° |

---

## 3. Functional Requirements

### 3.1 Navigation & Control (NAV)
- **NAV-1:** System shall support GPS-based surface navigation
- **NAV-2:** System shall implement IMU-based dead reckoning for submerged operation
- **NAV-3:** System shall fuse GPS and IMU data for position estimation
- **NAV-4:** System shall accept and store minimum 10 waypoints per mission
- **NAV-5:** System shall implement waypoint-following logic with configurable acceptance radius
- **NAV-6:** System shall maintain heading control within ±5° of target heading

### 3.2 Depth & Buoyancy Control (DBC)
- **DBC-1:** System shall achieve neutral buoyancy at target operating depth
- **DBC-2:** System shall implement active buoyancy control system (piston or bladder)
- **DBC-3:** System shall control depth within ±0.5m of setpoint
- **DBC-4:** System shall include pressure/depth sensor with 0.1m resolution
- **DBC-5:** System shall implement emergency surfacing capability

### 3.3 Propulsion & Maneuvering (PROP)
- **PROP-1:** System shall provide thrust in forward/reverse directions
- **PROP-2:** System shall provide yaw control (turning)
- **PROP-3:** System shall optionally provide pitch and roll control
- **PROP-4:** Thrusters shall be controllable from 0-100% power in both directions
- **PROP-5:** System shall maintain minimum controllability at 0.5 m/s speed

### 3.4 Communication & Control (COMM)
- **COMM-1:** System shall support remote control mode via RF link
- **COMM-2:** System shall transmit telemetry data (position, depth, battery, status)
- **COMM-3:** Telemetry update rate shall be minimum 1 Hz when surfaced
- **COMM-4:** System shall support mission upload and parameter updates
- **COMM-5:** System shall implement emergency stop/kill switch functionality
- **COMM-6:** System shall surface and loiter if communication is lost for >60 seconds

### 3.5 Power Management (PWR)
- **PWR-1:** System shall operate from rechargeable battery system
- **PWR-2:** System shall monitor and report battery voltage and current
- **PWR-3:** System shall implement low-battery warning at 30% capacity
- **PWR-4:** System shall initiate return-to-home at 20% battery capacity
- **PWR-5:** System shall support minimum 30-minute mission duration
- **PWR-6:** System shall implement power distribution with overcurrent protection

### 3.6 Data Logging & Diagnostics (LOG)
- **LOG-1:** System shall log all sensor data at minimum 10 Hz
- **LOG-2:** System shall log mission events (waypoint reached, mode changes, errors)
- **LOG-3:** System shall store logs to non-volatile memory
- **LOG-4:** System shall support log retrieval for post-mission analysis
- **LOG-5:** Logs shall be timestamped with synchronized clock

### 3.7 Safety & Recovery (SAFE)
- **SAFE-1:** Hull shall be rated for 1.5x maximum operating depth
- **SAFE-2:** System shall include visual marker/flag for surface detection
- **SAFE-3:** System shall include acoustic locator beacon
- **SAFE-4:** System shall surface if critical system failure detected
- **SAFE-5:** Buoyancy system shall default to positive buoyancy on power loss
- **SAFE-6:** System shall include tether attachment point for recovery

---

## 4. Non-Functional Requirements

### 4.1 Reliability & Robustness
- **REL-1:** System shall operate reliably in 90% of planned test conditions
- **REL-2:** Electronics shall be protected from water ingress (IP68 minimum)
- **REL-3:** System shall gracefully handle sensor failures (fail-safe modes)
- **REL-4:** Critical systems shall have monitoring and redundancy where feasible

### 4.2 Maintainability
- **MAINT-1:** Battery shall be field-replaceable without tools
- **MAINT-2:** Major subsystems shall be modular for independent testing
- **MAINT-3:** Hull shall be accessible for electronics service
- **MAINT-4:** Firmware shall be updateable without disassembly

### 4.3 Usability
- **USE-1:** Mission planning shall be completable within 10 minutes
- **USE-2:** Pre-mission checks shall be documented and <15 minutes
- **USE-3:** User interface shall provide clear status and diagnostic information
- **USE-4:** System shall provide visual/audio feedback for key states

---

## 5. Constraints

### 5.1 Physical Constraints
- **Overall length:** 1.7 meters (±0.1m)
- **Maximum diameter:** 200mm (hull constraint)
- **Total mass:** Target 15-25 kg (for neutral buoyancy tuning)
- **Transportability:** Fit in standard vehicle with 2-person carry

### 5.2 Budget Constraints
- **Total project budget:** TBD (specify target budget)
- **Component sourcing:** Hobby-grade and COTS components preferred
- **Manufacturing:** Accessible fabrication methods (3D printing, basic machining)

### 5.3 Timeline Constraints
- **Phase 1 (Design & Simulation):** 3 months
- **Phase 2 (Prototype Build):** 2 months
- **Phase 3 (Testing & Validation):** 2 months
- **Target completion:** 7 months from project start

### 5.4 Technical Constraints
- **Power:** Single battery system, no external power
- **Materials:** Waterproof construction, corrosion-resistant in salt water
- **Computing:** Embedded systems (Arduino/Raspberry Pi class)
- **Software:** Open-source tools and libraries preferred

---

## 6. Interface Requirements

### 6.1 Mechanical Interfaces
- Thruster mounting provisions with standard bolt patterns
- Electronics bay with cable routing paths
- Ballast/buoyancy system integration volume
- Sensor mounting locations (IMU, GPS antenna, pressure sensor)

### 6.2 Electrical Interfaces
- Main power bus: 12V or 14.8V (4S LiPo) nominal
- Control signals: Standard PWM or serial protocols
- Sensor interfaces: I2C, SPI, UART as required
- Emergency stop circuit (hardware-level)

### 6.3 Software Interfaces
- Control loop update rate: 50-100 Hz
- Mission data format: JSON or YAML
- Telemetry protocol: MAVLink or custom lightweight protocol
- Log data format: CSV or binary with documented structure

---

## 7. Verification & Validation

### 7.1 Verification Methods
| Requirement Category | Verification Method |
|---------------------|---------------------|
| Navigation & Control | Simulation + Field Testing |
| Depth Control | Pool Testing + Field Testing |
| Propulsion | Bench Testing + Pool Testing |
| Communication | Bench Testing + Field Testing |
| Power Management | Bench Testing + Endurance Testing |
| Safety | Inspection + Failure Mode Testing |

### 7.2 Test Phases
1. **Component Testing:** Individual subsystems on bench
2. **Integration Testing:** Combined systems in controlled environment
3. **Pool Testing:** Shallow water functional validation
4. **Field Testing:** Open water mission execution

---

## 8. Assumptions & Dependencies

### 8.1 Assumptions
- Operators have basic technical knowledge and training
- Operating environment is free of major obstacles (nets, debris)
- GPS signal available for surface navigation
- Testing facilities (pool and safe water body) are accessible

### 8.2 Dependencies
- Component availability (thrusters, sensors, batteries)
- Access to fabrication tools (3D printer, basic machining)
- Simulation software licenses (MATLAB/Simulink or open-source alternatives)
- Test site access and permits if required

---

## 9. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-11-12 | Mission Architect | Initial draft |

---

## 10. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Mission Architect | | | |
| Lead Engineer | | | |
| Safety Officer | | | |

---

**Notes for Team:**
- This is a living document - propose changes via change request process
- Requirements marked with strikethrough are deferred to future versions
- Questions or clarifications: Contact Mission Architect