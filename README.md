# Zan.Gui.DataTable

高性能企业级数据表格控件包，通过 `DataGrid : Node` 加入 Zan.Gui 布局树，采用 `O(viewport)` 虚拟化渲染，支持十万级数据流畅滚动、多类型行内编辑、公式求值、透视表与分片可取消导出。

## 核心能力

- **数据引擎 (`Zan.Gui.DataTable.Engine`)**
  - `GridModel` / `GridColumn` / `GridRow`：支持 `Text`、`Number`、`Date`、`Bool`、`Currency`、`Percent`、`Badge`、`Progress`、`Sparkline`、`Formula`、`Select`、`Image`、`Link` 13 种列类型。
  - 排序与筛选：多列排序、7 阶段 `ColumnFilter`（按值、文本 4 模式、批量多行词条、比较/区间 + `IncludedStates` 非数值状态保留、11 种相对日期预设、Top-N/均值排行、条件格式联动）、复合 `FilterNode`（AND/OR）、`SlicerSpec` 切片器与全局快速检索。
  - 分组与汇总：多级分组折叠、列汇总（`Sum`/`Avg`/`Min`/`Max`/`Count`/`DistinctCount`/`SelectedCount`）、透视表 (`BuildPivot`) 与下钻 (`DrillDownPivot`)、行列转置 (`Transpose`)。
  - 树形与主从明细：`TreeMode` 父子展开折叠、`DetailProvider` 卡片与内嵌完整子表格主从展开。
  - 公式与校验：`GridFormula`（算术、`ROUND`/`IF`/`SUM`、除零与循环引用保护）、`GridFormatting`（高亮/DataBar/热力色阶/色点）、`GridValidation` 规则拦截与红框提示、事务级 `Undo`/`Redo` 与 Excel 填充柄/TSV 剪贴板粘贴。
- **交互视图 (`Zan.Gui.DataTable.View`)**
  - `DataGrid` 继承 `Node`，支持布局、主题、`OnContextMenu` 与强类型业务实体列表一键绑定 `BindRows<T>`。用 `HitTestCell` 将窗口坐标转换为模型行号和列键。
  - `DataGridWidget` 是 `DataGrid.View` 使用的虚拟化视图，支持左右冻结列、多级分组表头、列宽拖拽/双击自适应/拖拽换序、独立汇总行与分页状态栏、分组右键上下文菜单、选区快捷可视化图表 (`OpenSelectionChartPopup`) 与行列转置一键切换 (`ToggleTransposeView`)。
  - **窗口级 `Layer` 标准控件树浮层**：挂载于 `Window` 时，表头下拉筛选面板（`Layer.Popover` 4 页签渐进披露：全量候选值分页 + 自动获焦搜索框、实时生效文本筛选、支持 `Cmd/Ctrl+V` 整列粘贴的批量 `Textarea`、数值双拇指区间 `Slider` + `IncludedStates` 状态词勾选、日期内嵌 `Calendar` 与列自定义扩展页签 `GridHeaderTab`）、列管理器（`ColumnChooser`）、条件格式编辑器（`CfPopup`）、复合高级筛选构建器（`FilterBuilder`，`Layer.Window`）与单元格下拉框（`SelectPopup`）全部由窗口级 `Layer` 承载，突破表格局部视口裁切，支持近底边自动向上翻转、外部点击与 `Esc` 收起。
  - 多类型行内编辑器 (`DataGridWidget.Editors.zan`)：
    - `ColumnType.Bool`：单击或聚焦按 `Space` 切换布尔值。
    - `ColumnType.Select`：双击或 `Enter`/`Space`/`F2` 打开 `Layer.Popover` 下拉选择弹窗，支持鼠标与 `Up`/`Down`/`Enter`/`Esc` 键盘选择。
    - `ColumnType.Date`：强校验 `YYYY-MM-DD`（含闰年天数），编辑态支持 `Up`/`Down`（或 `+`/`-`）按天步进。
- **导入导出 (`Zan.Gui.DataTable.Adapters`)**
  - `GridExport`：CSV / JSON / HTML / Excel SpreadsheetML（单表与多工作表 `WorkbookSource`）/ 可打印报表 HTML。
  - `GridExportJob`：分片可取消导出任务（`Step` 逐批推进、进度回调 `GridExportProgress(DoneRows, TotalRows, Percent)` 与随时 `Cancel()`）。

## 快速示例

```csharp
using Zan.Gui.Core;
using Zan.Gui.DataTable.Engine;
using Zan.Gui.DataTable.View;
using Zan.Gui.DataTable.Adapters;

GridModel model = new GridModel();
GridColumn colStatus = new GridColumn("status", "状态", ColumnType.Select, 120);
colStatus.Editable = true;
colStatus.SelectOptions.Add("待处理");
colStatus.SelectOptions.Add("已完成");

GridColumn colDate = new GridColumn("due", "截止日期", ColumnType.Date, 120);
colDate.Editable = true;

model.AddColumn(colStatus).AddColumn(colDate);
model.AddRow(new GridRow("r1").Set("status", "待处理").Set("due", "2026-05-01"));
model.Refresh();

Node root = new Node(NodeKind.Column);
DataGrid grid = new DataGrid(model);
Node popup = new Node(NodeKind.ContextMenu);
popup.Visible = false;
grid.Flex = 1;
grid.OnContextMenu = (ContextMenuEvent e) => {
    int row = -1;
    string key = "";
    if (!grid.HitTestCell(e.X, e.Y, out row, out key)) { return; }
    popup.ClearMenuItems();
    popup.AddMenuItem(new MenuItem("按此值筛选", "filter", "", () => {
        model.SetColumnFilter(key, model.Rows[row].Get(key));
    }));
    popup.PopupX = e.X;
    popup.PopupY = e.Y;
    popup.Visible = true;
    e.Handled = true;
};
root.Add(grid);
root.Add(popup);

// 分片可取消导出
GridExportJob job = new GridExportJob(model, GridExportFormat.Csv, 500);
string csv = job.RunToCompletion((p) => { /* p.DoneRows, p.TotalRows, p.Percent */ });
```
