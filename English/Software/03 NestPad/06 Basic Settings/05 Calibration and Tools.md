
### Calibration and Tools

The Calibration and Tools page provides device self-check and device setup tools.

<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/校准工具-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


#### Self Diagnosis

After this function is enabled, the device automatically starts the self-check when powered on. You can also tap **Start Diagnosis** on the current page to manually start the check and verify whether communication with each functional module is normal.


<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/开机自检-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


#### Probe Control

This function allows you to manually extend and retract the probe. Tap **Move Down** to extend the probe, or tap **Move Up** to retract it.

<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/探针控制-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


#### Probe Calibration

Probe calibration corrects probe offsets along the X, Y, and Z axes to improve the accuracy of automatic centering and positioning. Because calibration involves actual cutting, prepare the blank and tool as specified below, then follow the on-screen instructions to complete the procedure.

> [!danger] Danger
> 
> - Do not touch the blank or probe during calibration. Keep your hands and tools out of the machine's travel area.
>   
> - Do not open the protective door or touch moving machine components during machining.

> [!caution] Caution
>
> - The machine cuts the blank during probe calibration. Before starting, make sure the blank is securely clamped, the tool is installed correctly, and the machining area is clear of foreign objects.
>   
> - Do not perform a machine zero return during probe calibration. This may shift the machine zero position and cause calibration error.
>   
> - If an abnormal condition, power loss, or interruption occurs, stop the procedure and restart it according to the troubleshooting instructions in this guide.

**Tools and Materials**

- Steel blank for calibration, at least 50 × 50 × 20 mm
- 6 mm flat end mill installed in tool position T1
- Soft brush or vacuum cleaner for removing chips and dust from the groove in the blank and around the probe

**Calibration Procedure**

1. Secure the steel calibration blank (at least 50 × 50 × 20 mm) on the worktable. Ensure it is firmly clamped and that a 6 mm flat end mill compatible with the calibration program is installed in tool position T1.

<p align="center"><img src="https://docs.worksbase.com/maintenance/maintenance-probecalibration5.jpg" width="480px" height="auto"/></p>


2. Tap **Home > Settings > Calibration > Probe Calibration** to enter the probe calibration page in NestPad. Check the on-screen instructions and machine status, then tap **Start Calibration**.

<p align="center"><img src="https://docs.worksbase.com/maintenance/maintenance-probecalibration1_en.png" width="480px" height="auto"/></p>


3. After calibration is complete, the system switches to the automatic centering interface. Follow the instructions provided on the interface.

<p align="center"><img src="https://docs.worksbase.com/maintenance/maintenance-probecalibration2_en.png" width="480px" height="auto"/></p>


4. After automatic centering is complete, the system switches to the machining interface. Recheck the blank, tool, and protective door. Close the protective door and tap **Start**. Wait for the calibration groove to finish machining.

<p align="center"><img src="https://docs.worksbase.com/maintenance/maintenance-probecalibration3_en.png" width="480px" height="auto"/></p>



5. After machining is complete, the system returns to the calibration interface and prompts you to remove the chips. Wait until the machine has come to a complete stop, then open the protective door in accordance with the machine's safety procedures. Use a soft brush or vacuum cleaner to remove chips from the groove. Keep the blank and fixture in place during cleaning. After cleaning, close the protective door and tap **Continue**.

<p align="center"><img src="https://docs.worksbase.com/maintenance/maintenance-probecalibration4_en.png" width="480px" height="auto"/></p>


6. The system automatically extends the probe to measure the bottom and surrounding area of the groove, then verifies the calibration result. Do not move the machine manually or touch the blank or probe during this process.

7. When the "Probe Calibration Successful" message appears, tap **Confirm**. The system automatically applies the calibration values, so no manual entry is required.

**Daily Cleaning**

Before and after each calibration, check the probe and surrounding area for chips, dust, or oil residue. Clean the probe and surrounding area promptly after machining, and remove any contamination before taking measurements.

If the probe is bent, loose, damaged, or malfunctioning, stop using it and contact technical support. Do not disassemble or adjust the probe mechanism yourself.

**Troubleshooting**

<table class="c500-publish-table" style="border-collapse:collapse;width:100%;max-width:100%;table-layout:auto;color:#222;line-height:1.6;;width:100%!important;border-collapse:collapse!important;border-radius:0!important;margin:.25em 0 1em!important;"><colgroup><col style="width: 32%" /><col style="width: 68%" /></colgroup>
    <thead>
        <tr>
            <th  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:6px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#becddc!important;font-weight:400!important;">Issues</th>
            <th  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:6px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#becddc!important;font-weight:400!important;">Corrective Action</th>
        </tr>
    </thead>
    <tbody>
        <tr><td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">Calibration failed</td>
            <td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">Remove chips from the groove as instructed on the screen. If the blank and fixture remain in place and the interface allows reprobeing, click <b>Probe Again</b>. If the blank has moved or the clamping setup has changed, tap <b>Start Calibration</b> to repeat the full calibration procedure.</td></tr>
        <tr><td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">System fails to return to the calibration interface after machining</td>
            <td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">Manually open the calibration page. The system will prompt you to remove chips from the groove; follow the prompt to continue the calibration process. If <b>Cancel</b> was selected accidentally, continue as instructed only if the blank and fixture have not moved and the interface still offers Probe Again. Otherwise, restart calibration.</td></tr>
        <tr><td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">Procedure interrupted or power loss</td>
            <td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">If power is lost during calibration or before machining begins, restart the procedure from the beginning. <br>
If power is lost while the calibration groove is being machined or the probe is taking measurements, replace the blank and repeat the machining process.</td></tr>
        <tr><td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">Risk of collision, probe malfunction, or machine alarm</td>
            <td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">Stop the procedure immediately, eliminate the hazard, and follow the on-screen instructions. Do not continue calibration if the probe, blank, or fixture is incorrectly positioned.</td></tr>
      <tr><td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">The emergency stop button is pressed during calibration</td>
            <td  class="c500-publish-cell" style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;text-align: left;;border:1px solid #333!important;border-radius:0!important;padding:8px 10px!important;color:#222!important;box-shadow:none!important;text-align:left!important;vertical-align:middle!important;background:#fafafa!important;">When the emergency stop button is pressed, all axes stop immediately, and the coordinate reference is lost. The current calibration data becomes invalid, and calibration cannot continue.
Release the emergency stop and reset the machine. Perform a homing operation to re-establish the coordinate reference, then tap <b>Start Calibration</b> to repeat the entire calibration procedure.</td></tr>
    </tbody>
</table>




#### Tool Lid Angle Reset

This function is used to calibrate the reference angle of the tool box door. If the system detects an abnormal door angle or the door does not open or close properly, perform this reset operation to recalibrate the door's opening and closing angles, ensuring that the door operates correctly.

**Prerequisites**

Before performing the reset, make sure there are no obstructions within the tool box door's range of motion.



**Procedure**

After confirming that it is safe to proceed, tap **Home > Settings > Calibration > Tool Lid Angle Reset** to access the Tool Lid Angle Reset page. Tap **Reset** to complete the angle calibration.


<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/机器校准-刀库门角度复位-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


#### Tool Box Calibration

<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/校准工具-刀库校准-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead>
<tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:5%;">No.</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:20%;">Name</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Description</th>
</tr></thead><tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">1</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Coordinate Information</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Displays the X, Y, and Z coordinates of the currently selected tool or tool setter.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">2</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Tool Number</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Displays the tool setter and tool numbers. When an item is selected, the coordinate information above is updated accordingly. </td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">3</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Check Position</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">After selecting a tool or the tool setter, click this button. The spindle moves directly above the corresponding tool or tool setter so that its position can be checked.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">4</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Save Position</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Saves and updates the current spindle coordinates as the coordinates of the selected tool or tool setter.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">5</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Jog Increment</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Sets the distance the spindle moves each time a motion button is clicked.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">6</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Z-Axis Height Settings</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Sets the fixed Z-axis height for tool retrieval.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">7</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Motion Panel</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Supports spindle movement along the X, Y, and Z axes. Use the <b>Hold</b> and <b>Release</b> buttons to control the collet.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">8</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Test</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Click <b>Test</b> to perform a tool pickup or tool-setting operation based on the currently selected tool or tool setter, verifying whether the current position is accurate.</td>
</tr>
</tbody></table>


**Calibration Procedure**

1. Select any tool position on the left, then tap **Check Position**. After the tool magazine cover opens, the spindle moves above the corresponding tool. Visually check whether the spindle is aligned with the tool.
2. Use the motion control panel on the right to move the spindle and adjust its position. Once the spindle is aligned with the tool, tap **Save Position** to save and update the coordinates of the current tool position.
3. After confirming that the spindle is aligned with the tool, you can also tap **Test** to verify that the tool pickup and return operations work properly and that the positions are accurate. Once everything is confirmed, tap **Confirm** on the calibration completion screen to save and update the coordinates of the current tool position.

   
   <p align="center"><img src="https://docs.worksbase.com/c500-manual/calibration-steps-851983b825.png" alt="" width="400" style="max-width:100%; height:auto;"></p>

   > [!caution] Caution
   >
   > The spindle should be aligned as closely as possible with the tool. When performing this operation, it is recommended to set the step size to 0.1 or 0.01 for fine adjustments to prevent collisions caused by accidental operation.
   > 
   > Before calibrating the tool setter, make sure a tool is installed in the spindle. Otherwise, the tool setter calibration cannot be completed.


#### Camera Rotation

Camera rotation corrects image orientation deviations caused by the camera's physical installation and aligns the image coordinate system. This ensures accurate coordinate calculations and recognition across all vision-based functions (e.g., camera monitoring, workpiece centering, visual inspection, and QR code recognition).

The device supports independent rotation settings for the Monitoring Camera and Centering Camera.

**Procedure**

1. Go to **Settings > Calibration > Camera Rotation** to enter the Camera Rotation page. Tap either the **Monitoring Camera** or **Centering Camera** to enter the corresponding preview and adjustment interface.

<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/校准工具-摄像头旋转1-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>

2. The left side shows the real-time camera preview, while the right side displays the current camera rotation angle.
   - Rotation Direction: Click **CW (clockwise)** or **CCW (counterclockwise)** to rotate the image.
   - Rotation Step: Select from 1°, 5°, 15°, or 90°. Click the step button to change the rotation increment applied each time.
   - The preview updates in real time as the image rotates, and the angle value updates accordingly.


   <p align="center"><img src="https://docs.worksbase.com/nestpad/英文/校准工具-摄像头旋转2-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


3. Adjust the image until its orientation matches the machine's physical orientation, then tap **Confirm** to save the settings. The settings are saved permanently and remain in effect even after the machine restarts.
   
   > [!note] Note
   > 
   > The two cameras have independent rotation settings. Adjusting one camera does not affect the other.
   >
   > After replacing, removing, reinstalling, or repositioning the camera, it is recommended to check and recalibrate its rotation direction.
   >
   > All vision-based functions (e.g., workpiece centering, object detection, and QR code recognition) use these rotation settings.
   
#### L-Shaped Locating Fixture Calibration

**L-Shaped Locating Fixture Calibration** automatically probes the fixture's reference points and calibrates its coordinates on the worktable.

The probe collects the fixture's reference points, allowing the system to automatically identify its installation mode (CNC or Laser) and calculate the fixture's corner coordinates and tilt angle.

The calibration results provide reference data for subsequent L-shaped locating fixture centering, helping ensure accurate workpiece zero-point positioning and reduce errors caused by manual tool setting.

**Pre-calibration Preparations**

<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead>
<tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:16%;">Items</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Description</th>
</tr></thead><tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Machine status</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Confirm that the machine has completed homing, all axes are moving normally, and there are no lingering alarms.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Probe</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Confirm that the probe is correctly installed, securely connected, and undamaged.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Fixture setup</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Confirm that the L-shape locating fixture is securely clamped in the designated position on the worktable and is within the system's recognizable probing range.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Communication</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Confirm that communication between the machine controller and the system is normal, with no disconnections or interference.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Work area</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Confirm that there are no extra workpieces, tools, or debris within the machine's travel range.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Emergency stop</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Confirm that the machine's emergency stop switch is functioning properly and can be triggered at any time in case of an anomaly.</td>
</tr>
</tbody></table>


Execute the L-shaped locating fixture calibration only after all the above conditions are confirmed.

**Procedure**
1. Secure the L-fixture in the designated position on the worktable, ensuring it is firmly clamped.
2. Tap **Home > Settings > Calibration > L-Fixture Calibration** to enter the calibration page, and then tap **Calibrate**. The system will enter the automatic execution process.

<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/校准工具-l型夹具校准-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>

3. The probe will sequentially complete the Z-axis surface height measurement of the worktable, X-axis edge finding, and Y-axis edge finding to collect the fixture's reference points and automatically determine the fixture's installation mode. After point collection is completed, the probe will retract, and the spindle will return to the safe height.

   > [!caution] Caution
   >
   > If a tool is installed in the spindle, it will first be returned to its home position to avoid the risk of a tool-probe collision. Subsequently, the spindle will be raised to a safe height, move to the preset probing start point, and extend the probe to prepare for measurement.

4. When the pop-up displays "Calibration Complete", tap Confirm. The system automatically saves the fixture's X and Y coordinates and tilt angle.

   > [!caution] Caution
   >
   > The L-shaped locating fixture must be recalibrated after initial installation, reinstallation, or any change in its position.
   >
   > Calibration involves automatic machine movements. Do not move the fixture or touch the probe during calibration to prevent probing failures or collisions.
   >
   > If an alarm, anomaly, or manual stop occurs during calibration, troubleshoot the issue and confirm equipment safety before restarting the calibration.

   > [!note] Note
   > 
   > Calibration parameters will be saved automatically. Directly view the corresponding fixture calibration data for both CNC and Laser modes.


#### Soft Limit Configuration

Soft limits are used to define the safe travel range of the spindle, restricting the axis movement range before the hard limits are triggered. As preemptive safety protection, it reduces the risk of machine collisions and protects the lead screws, tools, and workpieces. Since individual assembly errors exist in every machine, soft limits must be recalibrated after machine adjustments, spindle disassembly/assembly, or a collision.

When **Soft Limit Configuration** is enabled, the spindle triggers an alarm and motion is restricted if it exceeds the configured travel range. When disabled, only the first-level protection provided by the hardware limits remains active. This mode is intended only for maximum travel testing. Keep soft limits enabled during normal machining.


**Pre-calibration Preparations**

Before calibration, please confirm the following conditions are met:
- Ensure the tool has been removed from the spindle.
- Ensure that no 4-Axis, vise, or workpiece is installed on the worktable (The tool magazine can remain installed.)
- Ensure there are no obstructions or interference risks in the machining area.
- Ensure the machine is at its correct zero position. If the system detects a deviation, perform homing before proceeding.


**Procedure**
1. Tap **Home > Settings > Calibration > Soft Limit Configuration** to enter the soft limit settings page, and then tap **Start**. The system will enter the automatic calibration process.

<p align="center"><img src="https://docs.worksbase.com/nestpad/英文/校准工具-软限制设置-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>

2. Once calibration starts, the spindle will move sequentially towards the hard limits in the following directions: X-axis left, Y-axis rear, and Z-axis downward. Upon touching the hard limit, it will rebound by 1 mm in the opposite direction, and this position will be recorded as the soft limit boundary for the corresponding axis.

3. After the three axes are measured, the device will automatically return to its home position. The interface will display "Soft limit calibration complete." and automatically save the soft limit parameters for the X, Y, and Z axes.

   > [!caution] Caution
   >
   > Do not touch the spindle, cut power, or forcibly stop the device during calibration.

   > [!note] Note
   > 
   > Recalibrate the soft limits after removing and reinstalling the spindle, readjusting the machine, or any collision.










