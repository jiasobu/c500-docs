### G-code File Management


The system supports importing `.G-code` and `.NC` files. After importing a file, click **File** on the right side of the Device Status page to view its details.

Import Methods:

- Button Import: Click **+ Import G-code** on the device status page.
- Drag-and-Drop Import: Files can be dragged directly into the software interface for individual or batch import, with a maximum of 6 files per import.
- Keyboard Shortcut Import: Import files using Ctrl + I on Windows or Command + I on macOS.
- Open Project: Click **Menu > Open Project** to import the machining program.


<p align="center">
  <img src="https://docs.worksbase.com/neststudio/英文/g-code文件管理-en.png" alt="" width="480" style="max-width:100%; height:auto;">
</p>


<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead>
<tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:5%;">No.</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Function</th>
  <th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Description</th>
</tr></thead>
<tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">1</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">G-code List</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><ol><li>Click <b>G-code List</b> to open the G-code file list and view imported files.</li><li>Click a G-code file on the left side of the file list. The corresponding program code will be displayed on the right.</li><li>Supports file management, including viewing file details and deleting files.</li></ol></td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">2</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Import</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Import up to 6 files.<br>Supports importing the front- and back-side G-code files created on the Prepage page into the Device page simultaneously, with the option to select which face to machine.<br>Individual files larger than 500 MB are not supported.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">3</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">File Details</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For imported official files, detailed information is available, including the file name, machining mode, machining surface, stock material, stock dimensions, and tool information.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">4</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Remove File</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Click the <b>Remove File</b> button to delete the imported file.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">5</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">File List</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Displays the imported file's name, size, line count, and import time.</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">6</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Function Operations</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><ol><li>Set Work Orogin: Set the workpiece origin for the selected machining file. Once set, "Centered" will appear in the upper-right corner of the file. If the workpiece origin is set for another file before machining, the origin coordinates previously set for the first file will be overwritten.</li><li>Machining Assistance: Supports laser tracing and surface leveling auxiliary functions to help confirm the machining range and detect workpiece surface deviations before machining, optimizing machining preparation. The 4-Axis Machining Mode does not currently support machining assistance.<ul><li>Laser Tracing: Enabled by default. After setting the workpiece origin, the system automatically performs laser tracing. Laser tracing can also be triggered manually after workpiece centering is completed, provided the spindle is idle.</li><li>Surface Leveling: Automatically detects workpiece surface deviations and compensates for clamping and stock deformation errors to improve machining precision. The workpiece origin must be set before use.</li></ul></li><li>Start Processing: Click <b>Start Processing</b> to send the machining file to the device and begin machining.</li></ol></td>
</tr>
</tbody></table>

