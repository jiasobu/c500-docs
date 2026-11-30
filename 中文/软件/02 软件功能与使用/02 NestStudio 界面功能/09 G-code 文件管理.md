### G-code 文件管理

系统支持导入 `.G-code`、`.NC` 格式文件，导入完成后可在设备状态页面点击右侧的 **文件** 查看详细信息。

**导入方式**：
- 按钮导入：在设备状态页面点击 **+ G-code**。
- 拖拽导入： 支持将文件直接拖入软件界面进行导入，可单个或批量导入，最多导入 6 个文件。
- 快捷键导入：可通过快捷键 Windows：Ctrl+I、Mac：Command + I 进行导入。
- 打开项目导入：点击 **菜单 > 打开项目**，导入加工程序。


<p align="center">
  <img src="https://docs.worksbase.com/neststudio/中文/g-code文件管理-zh.png" alt="" width="480" style="max-width:100%; height:auto;">
</p>


<table style="border-collapse:collapse;width:auto;max-width:100%;table-layout:auto;color:#222;line-height:1.6;margin-left:auto;margin-right:auto;">
<thead>
<tr>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;white-space:nowrap;min-width:50px;width:5%;">序号</th>
<th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">功能</th>
  <th style="border:1px solid #333;padding:6px 10px;background:#becddc;color:#222;font-weight:400;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">说明</th>
</tr></thead>
<tbody>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">1</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">G 代码列表</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><ol><li>点击 <b>G 代码列表</b>，打开 G-code 文件列表，查看已导入的文件。</li><li>在文件列表中点击左侧的 G-code 文件，右侧将同步显示对应的程序代码。</li><li>支持对文件进行管理，可查看文件详情或删除文件。</li></ol></td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">2</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">导入</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">导入文件，最多可导入 6 个文件。</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">3</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">文件详情</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">若导入官方文件，可查看文件详细信息：文件名称、加工模式、加工面、毛坯材料、毛坯尺寸及刀具信息等。</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">4</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">移除文件</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">点击 <b>移除文件</b> 按钮，删除导入的文件。</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">5</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">文件列表</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">显示导入的文件名称、大小、行数、导入时间。</td>
</tr>
<tr>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">6</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;">功能操作</td>
<td style="border:1px solid #333;padding:8px 10px;text-align:left;vertical-align:middle;overflow-wrap:anywhere;"><ol><li>设置工件零点：为所选的加工文件设置工件零点，设置完成后文件右上角显示“已分中”。若在加工前，对其他文件设置工件零点，将覆盖前一个已设置文件的零点坐标数据。</li><li>激光描边：默认开启，系统将在设置工件零点后，自动进行激光描边。</li><li>启动加工：点击 <b>启动加工</b>，系统将加工文件发送到设备进行加工。</li></ol></td>
</tr>
</tbody></table>


