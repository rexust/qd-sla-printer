# QD SLA printer

QD is a home-built stereolithography research printer. Two stepper motors and threaded rods position an 808 nm laser in X and Y. A third stepper motor moves the print stage in Z. An Arduino Mega 2560 with a RAMPS 1.4 shield runs the supplied Repetier-Firmware. Repetier-Host sends jobs over USB, and Slic3r generates the toolpath.

This guide takes an assembled QD prototype from software installation to a laser-disabled dry run and then to a first supervised print. The files describe the software configuration. The machine's wiring, Z reference, optical safeguards, and resin exposure settings must be verified on the physical prototype before printing.

## 1. Install the software

1. Download and extract this repository from GitHub using **Code → Download ZIP**. Keep the firmware folder structure intact.
2. Install [Repetier-Host](https://www.repetier.com/download-now/) for your operating system. On Windows, run the installer and keep **Slic3r** selected if the installer offers component choices. On Linux, follow the download page's AppImage and serial-access instructions. On macOS, use the Mac build if it runs on your system. The menu names below follow the Windows interface and may differ on other platforms. [Repetier-Host installation guide](https://www.repetier.com/documentation/repetier-host/rh-installation-and-configuration/)
3. Install the [Arduino IDE](https://www.arduino.cc/en/software). In **Boards Manager**, install **Arduino AVR Boards** if it is missing. [Arduino Mega 2560 setup guide](https://docs.arduino.cc/tutorials/mega-2560/getting-started/)
4. If your Repetier-Host build does not provide Slic3r, install [standalone Slic3r](https://manual.slic3r.org/getting-slic3r/getting-slic3r). It can export a G-code file you can open in Repetier-Host.

## 2. Upload the firmware

Keep laser power physically disconnected during firmware upload, setup, and motion tests. Use a USB data cable. Leave the external motor supply off during the firmware upload.

1. Open [Repetier.ino](arduino%20Mega2560/Repetier-Firmware-2024-11-18/Repetier-Firmware/Repetier/Repetier.ino) in the Arduino IDE. Leave the accompanying files, including `Configuration.h` and `src/`, in the same sketch folder.
2. Select **Tools → Board → Arduino AVR Boards → Arduino Mega or Mega 2560**. If **Processor** is shown, select **ATmega2560**. Select the board's USB port under **Tools → Port**.
3. Click **Verify**, then **Upload**. After the upload succeeds, close the Serial Monitor and any other program using the port.
4. If no port appears, reconnect the board with a known data cable and check which port appears. If your board uses a separate USB-to-serial chip, use the board vendor's driver instructions.

The supplied firmware uses **115200 baud**, enables X/Y/Z minimum endstops, and defines a **100 × 65 × 100 mm** travel envelope. It enables servo control on pin 11, disables native Repetier laser control, and configures zero extruders and no heated bed. [Firmware configuration](arduino%20Mega2560/Repetier-Firmware-2024-11-18/Repetier-Firmware/Repetier/Configuration.h)

## 3. Set up Repetier-Host

Open **Printer Settings**, create a profile named **QD SLA**, and enter these values. Assign the USB port detected on your computer. The original Windows setup used `COM3`.

| Setting | Value |
| --- | --- |
| Connector | Serial Connection |
| Baud rate | 115200 |
| Transfer protocol | Repetier Protocol |
| RTS and DTR | Low to High |
| Receive cache | 127 |
| Communication timeout | 40 seconds |
| Ping-pong communication | Off |
| Firmware type | Repetier-Firmware |
| Saved manual X/Y and Z feed rates | 4800 and 1000 mm/min |
| Printer shape | Classic Printer |
| Home X, Y, Z | 0, 0, 0 |
| Bed left and front | 0 mm |
| Print area width × depth × height | 100 × 65 × 100 mm |

Use the [original Repetier-Host settings](Repetier%20Setup/Modified_Setting%20%28Please%20read%20before%20print%29.txt) for the remaining saved fields. The original Host setup lists X/Y maxima of 200 mm. Use the smaller firmware and slicer envelope when reviewing motion or placing models. The Host also shows inherited FDM fields such as nozzle diameter and heater temperatures. Keep heater and extrusion controls unused, and disable periodic temperature polling if it causes communication problems.

Save the profile and click **Connect**. Look for a firmware response in the log. If the port is busy, close the Arduino Serial Monitor or any other sender. If the port opens but the firmware does not respond, verify the port and baud rate and confirm the upload succeeded.

## 4. Check the mechanics with laser power disconnected

1. With the vat empty or removed, check that the threaded rods, carriage, and stage can move clear of obstructions. Keep an independent power cutoff within reach.
2. Power the motor electronics and use Repetier-Host's manual G-code input to send `M119`. Check each minimum endstop at rest and while manually actuated. Verify that only the expected switch changes state. Keep clear of moving parts.
3. Once an axis's endstop is verified and there is clearance, home that axis individually. Be ready to cut motor power if motion starts in the wrong direction or the switch fails to stop it. Use small jogs from the homed position to confirm direction and compare commanded travel with measured travel.
4. Verify where the physical Z home and first-layer positions fall relative to the vat, stage, and build surface. The source files do not establish a usable first-layer gap. Resolve any discrepancy before running a sliced job.
5. With the laser supply disconnected, verify that the servo shutter covers and uncovers the beam path as expected. Check what happens at job start, after the final layer, and after stopping a job. The shutter is part of the print mechanism. Laser isolation must come from an independent hardware cutoff and interlocked enclosure.

## 5. Import the Slic3r profile

1. Open the **Slicer** tab in Repetier-Host, select **Slic3r**, and open its configuration window. You can also open standalone Slic3r.
2. In Slic3r, choose **File → Load Config** and open [Config for printing.ini](Sli3cer%20setup/Config%20for%20printing.ini). Save the loaded Print, Filament, and Printer settings as named QD presets if your interface exposes those categories, then select them for the job. [Slic3r configuration guide](https://manual.slic3r.org/configuration-organization/configuration-organization)
3. Confirm a **100 × 65 mm** footprint, **Repetier** G-code flavor, and **0.5 mm** saved layer height. The profile was supplied for this prototype, so check the generated job against the actual machine before use.
4. Import a small STL, place it inside the usable XY area, slice it, and inspect the layer preview. In standalone Slic3r, export the G-code and open it in Repetier-Host.

## 6. Review the G-code and run a dry test

Review the generated file from beginning to end before starting motion. The saved profile includes the following behaviors.

| Saved behavior | What to verify |
| --- | --- |
| Start code homes all axes and moves to Z = 30 mm | Verify endstops, starting clearance, and the effect of the saved fast Z move. |
| Before each layer, the script commands the shutter to cover the beam, then requests a 30 mm relative Z move | Check the complete Z trajectory, including intermediate moves and the next absolute Z target. Keep every move within the actual clearance and travel. |
| Layer code commands the shutter to uncover the beam | Confirm the physical shutter response and whether the beam would remain exposed during travel moves. |
| Slic3r settings include 205 °C first-layer and 200 °C later-layer temperatures | Look for inherited heater commands such as `M104`, `M109`, `M140`, or `M190` and exclude them from the job. Review extrusion moves and confirm they have no unintended effect. |
| End code disables the steppers and contains no explicit shutter-close command | Check whether the stage can move with the motors off. Establish and verify a shutter-close step and independent laser shutdown for normal completion and abort. |

Keep laser power disconnected and run the entire reviewed job in Repetier-Host with an empty or removed vat. Watch homing, Z lifts and returns, carriage clearance, shutter movement, and the final stage position. Test stopping a job while the laser is still disconnected. Resolve unexpected motion, collisions, serial errors, or shutter state before repeating the dry run.

## 7. Run the first supervised print

The 808 nm beam is near-infrared and can injure eyes without a reliable visible cue. Before energizing it, have the prototype's enclosure, interlocks, beam containment, and independent cutoff reviewed under your lab's laser safety procedure. Keep the enclosure closed during operation and use only the approved viewing method. [OSHA laser safety guidance](https://www.osha.gov/enforcement/directives/std-01-05-001)

1. Confirm that the resin or research formulation cures at 808 nm. Use a lab-approved exposure procedure and settings established for that formulation and optical setup. The supplied files contain no validated laser power or exposure recipe. Follow the resin's safety data sheet for handling and cleanup.
2. With laser power isolated, install the vat and stage, confirm the verified Z reference and first-layer gap, and prepare the resin according to your lab procedure.
3. Load the same file that passed the dry run. Close the enclosure, enable the laser through the approved hardware controls, and start the job in Repetier-Host. Supervise the printer throughout the job. Use the independent cutoff if motion, communications, the enclosure, or shutter behavior becomes abnormal.
4. At completion, isolate laser power before opening the enclosure. Follow the validated stage, part removal, cleaning, and post-cure procedure for the formulation. Record the model, profile revision, layer height, resin batch, exposure settings, and result so the trial can be reproduced.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Board appears in Arduino IDE but Host cannot connect | Close the Serial Monitor, reselect the actual USB port, and verify 115200 baud. |
| Axis moves away from its home switch | Stop motion. Verify endstop state and axis direction with the laser disconnected before trying again. |
| Stage approaches a limit or collides during a layer change | Check the physical Z reference and every intermediate 30 mm lift in the generated file. Repeat the dry run after changes. |
| Job waits for heat | Review the generated file for inherited FDM temperature commands and check Host temperature polling. |
| Shutter fails to cover the beam at the end or on abort | Isolate laser power. Check the end script and hardware shutdown behavior before another enabled run. |
| Motion works but the resin does not cure | Verify wavelength compatibility and the lab's exposure calibration. Keep laser power isolated while investigating the machine. |

[Original project setup notes](Please%20read%20before%20use%21%21%21%21%21%21%21%21%21%21%21%21%21%21.txt)
