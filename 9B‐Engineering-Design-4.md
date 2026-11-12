### 🎛️ System Architecture & Functional Clustering Blueprint

To optimize hardware-software interoperability, our photogrammetry system is partitioned into four distinct functional clusters. This modular architecture decouples mechanical motion, optical data acquisition, telemetry feedback, and core computational processing to ensure scalable development.

| Module / Subsystem | Primary Function | Core Components & Technical Features |
| :--- | :--- | :--- |
| **Object Rotation** | Position, orient, and rotate target objects precisely for multi-angle scanning profiles. | ⚙️ Motorized platform • Manual override tracking • Servo-motor interfaces • Positioning sensors |
| **Image Capture** | Acquire hyper-resolution visual data from overlapping perspectives to feed reconstruction pipelines. | 📷 DSLR/Mirrorless bodies • Macro lens systems • Specialized ring lighting • Camera arm mounts |
| **Task Completion** | Provide clear visual, auditory, and systemic status feedback regarding process milestones and errors. | 🚨 Blinking dual-color LEDs • Audible alert buzzers • Calibration screens • Error notification matrices |
| **Processing & Control** | Manage core data pipelines, execute system logic, hosting user interfaces and 3D modeling scripts. | 💻 Workstation PC/Laptop • Control UI software • CAD modeling suites • Arduino/Raspberry Pi microcontrollers |

*   **🔄 Mechanical & Optical Synchronization** • Orchestrating physical object manipulation via automated servo platforms in tandem with high-fidelity camera arrays to eliminate spatial blind spots.
*   **💻 Intelligent Telemetry & Computation** • Monitoring operational health via localized status indications while driving dense point cloud generation and texturing workflows on the primary compute host.
<img width="1000" height="557" alt="image" src="https://github.com/user-attachments/assets/f2d5dc8a-ea5c-420a-9945-4138806ce51e" />


### 📂 Master Subsystem Directory

To ensure structured development and parallel engineering tracks, our photogrammetry deployment framework is organized into three primary hardware and telemetry subsystems. Mapping out these core architectural segments establishes clean boundaries for team assignments, modular benchmarking protocols, and component integration testing cycles.

| SL. No. | Core Subsystem Designation | Operational Domain |
| :---: | :--- | :--- |
| **1** | Object Rotation | 🔄 Mechanical Automation & Positioning |
| **2** | Image Capture | 📷 Optical Data Acquisition & Lighting |
| **3** | Task Completion Indication | 🚨 Telemetry, UI Diagnostics & Alerting |

*   **🔄 Mechanical & Optical Modules [Subsystems 1 & 2]** • Driving precise physical orientation arrays and optical capture matrices to feed raw imagery smoothly into the data processing pipelines.
*   **🚨 User Interface & Telemetry [Subsystem 3]** • Managing localized sensor feedback, diagnostic validation loops, and multi-sensory notification layouts to improve total operator field control.
<img width="1000" height="367" alt="image" src="https://github.com/user-attachments/assets/f875a439-f474-4f89-a443-8660ef8056d2" />


### 🔀 Subsystem Interaction Details & Inter-Module Interface Specs

To achieve seamless operation across our photogrammetry system, we mapped out the spatial, data, and material interactions between our three core subsystems. This mapping establishes explicit communication boundaries and environmental dependencies required to construct our physical hardware interface and data routing pipelines.

| Source Subsystem | Target Subsystem A | Target Subsystem B | Integrated Interaction Details & System Behaviors |
| :--- | :--- | :--- | :--- |
| **Subsystem 1**<br>*(Object Rotation)* | **Subsystem 2**<br>🌐 *Spatial:* Camera faces rotating object<br>📊 *Data:* Rotating angle / position telemetry<br>🪵 *Material:* Light reflected from target | **Subsystem 3**<br>🌐 *Spatial:* Indicator near platform<br>📊 *Data:* Rotation completion status<br>🔌 *Material:* Electrical power routing | 🔄 Rotating the target object systematically changes visual perspectives for optimized overlapping multi-angle data acquisition.<br>🚨 Reaching fixed index angles triggers targeted feedback cues via the status indicators.<br>💡 Physical illumination reflections bounce off the spinning model directly into the camera optics. |
| **Subsystem 2**<br>*(Image Capture)* | **Subsystem 1**<br>🌐 *Spatial:* Camera aligned with platform<br>📊 *Data:* Capture command / rotation status<br>📸 *Material:* Photographic flash light | **Subsystem 3**<br>🌐 *Spatial:* Indicator visible near camera<br>📊 *Data:* Image capture completion status<br>🔌 *Material:* Electrical power routing | 📷 Exposure and shutter releases are hardware-synchronized with step-rotation indexing values to prevent blur.<br>🚨 Completing an individual exposure sweep triggers immediate diagnostic state updates.<br>⚡ Active strobes and flash systems emit controlled photon surges to cleanly isolate targets from backdrop ambient noise. |
| **Subsystem 3**<br>*(Task Indication)*| **Subsystem 1**<br>🌐 *Spatial:* Indicator near rotation rig<br>📊 *Data:* Rotation completion signal<br>🔌 *Material:* Shared electrical lines | **Subsystem 2**<br>🌐 *Spatial:* Indicator near camera unit<br>📊 *Data:* Photo capture completion signal<br>🔌 *Material:* Shared electrical lines | 🚨 Visual LED state arrays and acoustic buzzers activate instantly to broadcast mechanical movement step completions.<br>📊 Integrated display panel screens readout tracking stats to verify proper photographic execution loop cycles.<br>🔌 Shared logic voltage loops supply power blocks to run local board indicators without introducing cross-line interference. |

*   **⚡ Closed-Loop Control & Synchronization** • Merging hardware-level triggers between the motorized rotation chassis and camera shutter systems ensures uniform photo overlap margins while completely preventing capture routines during active platform acceleration periods.
*   **🌐 Environmental & Spatial Layout Boundaries** • Aligning components carefully sets fixed distances for optical depth-of-field fields, places visual warning indicators directly in user line-of-sight zones, and standardizes power line layouts to minimize cross-talk.
<img width="1024" height="386" alt="image" src="https://github.com/user-attachments/assets/ad8db9b4-b1aa-47f7-8d26-49d5d327f132" />



