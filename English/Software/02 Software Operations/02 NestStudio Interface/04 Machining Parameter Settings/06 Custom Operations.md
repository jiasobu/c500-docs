#### Custom Operations


Custom operations can be created in 3-Axis Standard Part Machining by clicking the Level 1 and Level 2 operation nodes in the process tree.

Nine operation types are available: planar milling, surface milling, drilling, thread, chamfer, corner cleanup, contour, pocket, and avoidance zone. Select the appropriate operation type based on the machining requirements, configure the tool and machining parameters, and generate the corresponding toolpath.


**Operation Type**

<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead>
<tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Operation Type</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Description</th>
  <th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Recommoned Tool</th>
</tr></thead>
<tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Planar milling</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Quickly mills the top surface of the stock down to the model's top surface for rapid planar machining.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Large-Diameter Flat-End Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Surface milling</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For machining complex 3D surfaces. Select a surface when creating the operation, with support for 3D offset and 3D contour toolpaths.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Ball-Nose End Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Drillng</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For drilling holes on model surfaces. Select the hole contours when creating the operation.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Smaller-Diameter Flat-End Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Thread</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For thread machining. Select the hole contours when creating the operation.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Thread Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Chamfer</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For deburring workpiece edges or machining chamfers.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Chamfer Mill / Flat-End  Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Corner cleanup</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For removing residual material from previously machined areas. Select the contour area from the previous operation.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Smaller-Diameter Flat-End Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Contour</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Generates toolpaths based on 2D contours, ideal for rapid roughing along contours.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Large-Diameter Flat-End Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Pocket</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">For vertical slot machining. Select the slot contour, and the system automatically detects the slot depth.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Flat End Mill</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Avoidance zone</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Select a surface and avoidance area. The tool mills downward while avoiding the designated area.</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">Flat End Mill</td>
</tr>
</tbody></table>


**Procedure**

1. Click the Level 1 or Level 2 operation nodes in the process tree.

2. Select the required operation type in the top toolbar; the corresponding parameter settings panel will be displayed on the right.

<p align="center"><img src="https://docs.worksbase.com/neststudio/英文/create-operation1-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p> 

3. In the parameter panel on the right, click the edge selection box.

<p align="center"><img src="https://docs.worksbase.com/neststudio/英文/create-operation2-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p> 

4. Set the tool type, tool parameters, and other relevant machining parameters.

<p align="center"><img src="https://docs.worksbase.com/neststudio/英文/create-operation3-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p> 

5. After configuring the parameters, click **Confirm**.

<p align="center"><img src="https://docs.worksbase.com/neststudio/英文/create-operation4-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p> 

6. Select the newly created custom operation in the process tree, right-click it, and select **Simulation Preview** to preview the toolpath and machining results.

<p align="center"><img src="https://docs.worksbase.com/neststudio/英文/create-operation5-en.png" alt="" width="480" style="max-width:100%; height:auto;"></p> 












