Tu-154M X-Plane SASL3 Alpha Project
The Tu-154M X-Plane SASL3 Alpha is an open-source systems overhaul and scripting initiative for the iconic Soviet Tupolev Tu-154M, designed for X-Plane 12 and X-Plane 11 (SASL 3.19+ required). It delivers modern, robust, and fully documented Lua code for custom system simulation, animation, and multiplayer (SmartCopilot) synchronization. All code is optimized for compatibility with the latest SASL plugin architecture and X-Plane’s evolving dataref system.

Key Features
Full DataRef Batch Management:
All system scripts use a batch approach for defining, reading, and writing DataRefs—including arrays and optional plugin support.

Modernized Lua Logic:
Each system script is optimized and refactored for SASL 3.19+ standards, removing deprecated patterns (findDataRef etc.), and ensuring safe array handling in all modern X-Plane environments.

SmartCopilot & Multiplayer Safe:
State updates and system writes are protected for both standalone and SmartCopilot sessions (using master/slave logic).

Robust Failure Simulation:
Many scripts support in-depth failure detection, including electrical, hydraulic, control surface, and landing gear logic, with realistic override and recovery handling.

Clean Developer Documentation:
Every DataRef is English-commented, with clear technical notes and up-to-date references to X-Plane 12’s DataRef system.

No Hardcoded Legacy Workarounds:
The codebase targets X-Plane 11 and 12 (SASL 3.19+), with no legacy X-Plane 10 support. All scripts gracefully handle missing or changed DataRefs.

System Coverage
The project covers (or is actively developing) scripts for:

Flight Controls:
Pitch, roll, yaw, force-feedback, boosters, trims, and full hydraulic integration.

Nosewheel Steering:
Custom logic for pedal/tiller/yaw axis mapping, plugin pushback detection, and array-safe steering writes.

Landing Gear:
Gear extension/retraction, emergency logic, full array support for deflection and deploy status, and advanced failure scenarios.

PNP & Navigation Gauges:
Batch logic for navigation sources (NAV1/2, KLN, RXP, GNS, NVU), flag switching, and SmartCopilot sync.

Radar & Weather Display:
Fully animated sweep, custom EFIS integration, and range-dependent visuals.

Pressure Control & Bleed:
Modernized pressurization simulation with robust fallback logic (no reliance on removed legacy DataRefs).

Overhead Panel:
All major switch groups, caps, buttons, and their sound/visual feedback.



Development Status
Alpha Release:
Many systems are complete but expect edge-case bugs, incomplete system coupling, or placeholder logic in certain failure and power scenarios.

Actively Maintained:
The project is open for feedback and community contributions. See GitHub for bug tracking, pull requests, and roadmap discussions.

Bug Reports: Use GitHub Issues or the project’s Discord.

Documentation: All scripts are fully commented in English for ease of extension.

FAQ
Q: Is this mod compatible with X-Plane 10 or legacy SASL?
A: No. You need X-Plane 11.50+ or X-Plane 12.

Q: Does this affect the original aircraft’s flight model?
A: Only at the system/simulation level—flight model parameters are not changed.

