# xq-res-rows

多行选择控件 [xq-rows](https://github.com/xqkeji/xq-rows) 的前端资源 **Composer 包**，只装构建产物（`src/js/`），不含 PHP 代码，**也不含任何 CSS**。

控件本身是「只读小表格 + 弹窗编辑」：一张表的内容全部存在一条隐藏域里，表单提交后服务端只收到一个字段（如 `leader='[{...}]'`），不会出现 `leader[0][uid]` 这类散字段。UI 只用 Bootstrap 5 已有类，不依赖 Jquery 库文件和 Vue、React 等框架技术。

## Install 安装

```bash
composer require xqkeji/xq-res-rows
```

`composer.json` 的 `extra` 钩子在 install / update / uninstall 时把包内 `src/` 拷到 `www/asset/xq-rows/`（卸载时删除该目录），所以站点里的实际地址是：

```
www/asset/xq-rows/js/xq-rows.min.js  →  /asset/xq-rows/js/xq-rows.min.js
```

宿主应用（如 `xq-app-admin`）在 `src/config/container.php` 的 `asset` 里按页面分组登记，分组键名自取，示例：

```php
'js' => [
    'xq-rows' => [
        'bootstrap/js/bootstrap.bundle.min.js',
        'xq-rows/js/xq-rows.min.js',
    ],
],
```

本包没有 `css` 分组要登记 —— 样式全部来自宿主已有的 `bootstrap.min.css`。

## 引入

```html
<script src="/asset/bootstrap/js/bootstrap.bundle.min.js"></script>
<script src="/asset/xq-rows/js/xq-rows.min.js"></script>
<script>xqRows()</script>
```

- `xqRows()` 无参数，做两件事：挂一个 document 级点击委托 + 渲染页面上已有的 `.xq-rows` 容器。所以要放在容器之后执行（页面底部或 `DOMContentLoaded` 回调里）；同一页多个实例互不干扰，页面上没有容器时只是白挂一个监听。
- `xq-rows.min.js` 是 IIFE 浏览器包，已把 `xq-util` 和 `xq-confirm` 内联进来，弹窗直接可用；代价是它会重写全局 `window.xqConfirm`。宿主页面若另外引了 `xq-res-xq-confirm`，两处只保留一份即可。
- 弹窗依赖 `window.bootstrap`（Bootstrap 5.3 的 Modal），必须先于本包加载 Bootstrap JS。
- **`.xq-rows-proto` 上的 `d-none` 是硬性要求**：本包不产出 CSS，也没有兜底样式，标记漏写 `d-none` 就会把弹窗原型表单直接泼在表格下面。

## 标记契约

服务端渲染出下面这套标记，脚本按结构接管：

| 标记 | 作用 |
| --- | --- |
| `.xq-rows` | 容器（脚本挂载点） |
| `table.table.table-bordered.table-sm.align-middle` | 只读展示表格，排版全交 Bootstrap |
| `thead th[field]` | 列顺序与数据键：`field` 即隐藏域 JSON 里的键；弹窗单元格标题取自这里 |
| `.xq-rows-body` | 由脚本按隐藏域渲染，服务端只出空 `<tbody>`；每行末尾自动追加「操作」列 |
| `.xq-rows-add` | 新增按钮，须在容器内 |
| `.xq-rows-proto.d-none` | 弹窗字段原型；`d-none` 必带（隐藏全靠 Bootstrap 这个工具类），克隆进弹窗时剥掉 `disabled`，避免原型自身参与提交 |
| `[data-key]` | 原型内每个字段的键；`select` 的 `option` 同时充当「值 → 文案」字典 |
| `input[type=hidden]` | 唯一数据载体，`value` 是行数组 JSON，`data-rows` 是文案 JSON |

`data-rows` 支持的键：`add` / `edit` / `rowEdit` / `del` / `none`，缺省用中文默认值（`添加` / `编辑` / `编辑` / `删除` / `暂无数据`）。表头的「操作」列由标记写死，脚本不读 `op`。

## 数据与交互规则

- 每行写入 `{键: 值, 键_text: 文案}`；下拉的文案取选中 `option` 的文本，文本框的文案等于自身。
- 展示时优先用 `option` 字典，历史值不在候选里则回落到 `*_text`，再回落到原值。
- 弹窗里首列（`thead` 第一个 `th[field]`）留空点确认不新增。
- 新增时若首列与已有某行同值，**覆盖该行**而不是追加；编辑则在原位置替换。
- 行内容为空数组时隐藏域写回 `""`，不写 `"[]"`。
- 所有写入 `tbody` 的文本经过 `& < > "` 转义。

## 与 npm 包的对应关系

`src/js/` 下的文件与 npm 包 [`xq-rows`](https://www.npmjs.com/package/xq-rows) 的 `dist/js/` 产物逐字节一致。需要 TS 类型或打包器 `import` 时用 npm 包（导出 `bindRows`）；本包只服务无打包器的服务端渲染页面。

升级：在 `xq-rows` 仓库跑 `npm run build`，用新的 `dist/js/xq-rows.js`、`xq-rows.min.js` 覆盖本包 `src/js/` 同名文件（版本 banner 由 `xq-banner` 写在每个文件首部）。
这一步已由 `xq-rows` 仓库的 `.githooks/pre-push` 在推 `v*` 标签时自动完成（同步提交推到 `main`，随后自动打标签并推送），所以正常发版不需要手工拷贝。本包号段与 npm 不同（同号等于发一个更低的版本，composer 永远选不到新产物），标签名由推标签时的 `XQ_RES_TAG` 指定，如 `XQ_RES_TAG=v1.0.4 git push --tags`。
