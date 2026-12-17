### Prepare Page


Click **Prepare** to enter the ready interface, where users can precisely adjust parameters related to model size, material selection, and process settings.


<p align="center"><img src="https://docs.worksbase.com/neststudio/%E8%8B%B1%E6%96%87/preparepage-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p>


<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead><tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:5%;">No.</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:10%;">Function</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Description</th>
</tr></thead><tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">1</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Top Menu Bar</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Includes Home, File Menu, Open file, Settings, Help, Messages, Account Login, Minimize, and Close software; Prepare page, Preview page, and Device page.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">2</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Project Files</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Lists currently created projects and the project being operated on; allows for quick creation of new projects.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">3</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Connect Device</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">1. Displays the current device connection status.<br>2. If the device is not connected, click <b>Disconnected</b> and select a wired or wireless connection method.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">4</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Mode</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">View the current machining mode of the file: 3-Axis Standard Part, 3-Axis Relief, 4-Axis Rotary Relief.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">5</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Type</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><p>The machining type options change automatically based on the selected machining mode. (4-Axis Rotary Relief Machining does not support setting the machining type.)</p><ul><li><b>Enable Pocketing Mode</b> (supported by both 3-Axis Standard Part and 3-Axis Relief): A machining method that leaves support material in place, connecting the model to the outer material. It is not limited by fixture types but results in greater material waste.</li><li><b>Outside-In Milling</b> (only supported by 3-Axis Standard Part): Mill the model inward from the outer edge of the material to minimise material waste. However, clamping options are limited (typically to vise clamping). Check that the model still has a suitable clamping area after flipping. Supports remaining stock preview.</li><li><b>Carved Surface</b> (only supported by 3-Axis Relief): Relief machining is performed only on the top surface of the material, without machining the outer contour. This helps prevent tool collisions with fixtures such as side clamps and allows the material dimensions to closely match the model dimensions.</li></ul></td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">6</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Process Tree</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Level 1: Project.<br>Level 2: Model, Material, Fixture, Machining Surface Settings.<br>Level 3: Operations (divided into primary and secondary operations).</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">7</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Report</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">After importing the model, the system automatically analyzes machining feasibility, identifies geometric features (e.g., planes, holes, slots, and curved surfaces), and generates a report.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">8</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Top Toolbar</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Provides quick access to common operations during project editing and machining preparation, including file and tool configuration, model management, and custom operations.<ul><li><b>File Tool Configuration</b>: Supports project file management and machining tool configuration.</li><li><b>Model Management</b>: Supports model importing, model setup, and other model-related operations.</li><li><b>Machining Setup</b>: Supports workpiece origin setting, machining face selection, model repair, one-click adaptive sizing, and support settings.</li><li><b>Custom Operation</b>: Supports creating machining operations based on machining requirements, including planar milling, surface milling, drilling, thread, chamfer, corner cleanup, contour, pocket, and avoidance zone.</li><li><b>Fixture Detection</b>: Supports identifying the current workholding method to provide a basis for subsequent machining setup.</li></ul></td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">9</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Worktable</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Displays the machining worktable view.  </td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">10</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Material Size</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Displays the material view.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">11</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Fixture</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Renders the corresponding fixture model.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">12</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">View Cube</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">
  <p>View Operations:<ul><li>Hold down the left mouse button and drag within the cube to rotate the view and pan it.</li><li>Click the <b>ISO</b> below to quickly switch the view direction.</li><li>View orientations include 3D, front, back, left, right, top, and bottom.</li></ul></p>
  <p>View Controls:<ul><li>Perspective/Orthographic Toggle: Click to toggle between perspective and orthographic views, or press P to toggle between them.</li><li>Reset: Click to restore the canvas perspective and zoom ratio to the initial state.</li><li>Pan Canvas: Click the <b>Hand</b> button, then hold down the left mouse button and drag to pan the canvas. Press Esc to exit pan mode.</li></ul></p></td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">13</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Create Toolpath</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Click <b>Create Toolpath</b> to generate and preview the toolpath for the model.</td>
</tr>
</tbody></table>


#### Top Toolbar

The top toolbar on the Prepare page provides quick access to project editing and machining preparation tools. It includes options for importing models, creating machining faces, configuring files and tools, managing and repairing models, creating custom operations, and detecting fixtures.

Available operations (e.g. model management, machining settings, and operation types) vary by machining mode. The toolbar automatically switches to display the functions available for the selected mode. Some functions are only available in specific machining modes. Refer to the software interface for the actual available functions.

<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead>
<tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Function</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Supported Modes</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Function Description</th>
</tr></thead><tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">File Tool Configuration</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">All Modes</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Supports project file management and machining tool configuration.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Model Management</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">All Modes</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Supports model import and adjustment of position, rotation, dimensions, and alignment.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Fixture Detection</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><ul><li>3-Axis Standard Part</li><li>3-Axis Relief</li></ul></td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Supports identifying the current fixture to provide a basis for subsequent machining setup.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Machining Settings</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">All Modes</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><p>Basic Functions: Origin setting, model repair, auto fit size.</p><p>Mode-Specific Functions:<ul><li>3-Axis Standard Part: Machining faces selection, support setting.</li><li>3-Axis Relief: Machining faces selection, support setting, model simplification.</li><li>4-Axis Rotary Relief: Machining faces selection, base setting, model simplification.</li></ul></p></td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Custom Operation</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">3-Axis Standard Part</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Supports creating planar milling, surface milling, drilling, thread, chamfer, corner clearup, contour, pocketing, and avoidance zone based on machining requirements.</td>
</tr>
</tbody></table>


#### Multi-Face Workpiece Setup

When **Outside-In Milling** is selected as the machining type and the fixture is set to Vise or None, click **Machining Faces** in the top toolbar to create a multi-face workpiece setup, which includes the top, bottom, front, back, left, and right faces.

After creating a multi-face workpiece setup, the view can be switched between multi-face and single-face modes. In the simulation preview, select the machining face to preview from the upper-left corner.


<div class="c500-callout c500-callout-note" style="position:relative;border:1px solid #2e9d62;border-left:6px solid #2e9d62;border-radius:3px;margin:22px 0 16px;padding:16px 18px 12px;background:#fff;">
<div style="position:absolute;top:-14px;left:10px;background:#fff;border:1px solid #2e9d62;border-radius:2px;padding:2px 10px;color:#2e9d62;font-weight:700;line-height:22px;">ⓘ Note</div>
<div style="padding-top:2px;line-height:1.75;color:#333;">One-Click SmartPath currently supports toolpath generation for up to two faces only. To create multi-face toolpaths, use Custom Operations in the top toolbar. When the workpiece is flipped, the system automatically checks whether the model can be securely clamped.</div>
</div>


<p align="center">
  <img src="https://docs.worksbase.com/neststudio/英文/多面工作台-en.png" alt="" width="480" style="max-width:100%; height:auto;">
</p>





