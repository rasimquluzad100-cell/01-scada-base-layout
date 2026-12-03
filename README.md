# 01-scada-base-layout

Week 1 task: Base SCADA/HMI layout, navigation frame, and `Screen Window` structure for a water reservoir and main canal.

## Key Notes
- **SCADA vs HMI:** HMI is mostly for local operator view and control; SCADA collects data, monitors larger systems, handles alarms, and stores history.
- **Hierarchy (ISA-95):** Field devices (sensors, pumps, valves) -> PLC/RTU -> SCADA -> Management/Analytics.

## Screen Layout (`1920x1080`)
1. **Header:** Project title, date/time, and active alarm count.
2. **Navigation:** Buttons for Overview, Main Canal, Water Reservoir, Trends, and Alarms.
3. **Screen Window:** Main work area that changes based on the selected view.

## Next Steps
- Add layout diagram/screenshots and set up project and network settings in the engineering environment.

<img width="935" height="787" alt="image" src="https://github.com/user-attachments/assets/42879f11-3533-47c3-a9ca-8636af3c7de2" />
