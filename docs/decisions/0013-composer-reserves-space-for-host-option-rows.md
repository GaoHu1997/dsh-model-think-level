# 0013 — 输入框菜单为宿主自己的选项行留出高度

状态：已接受

## 背景

内核 0.2.x 把「启用智能体团队协作」从独立入口搬进了输入框右下的**模型与推理等级菜单**：Agent-Team 的 Web 端把开关注册到 `conversation.input.model.options` 这个 list 槽，由 `ModelSelect` 渲染在根面板里、两行单元格之下（`TeamModeToggle.tsx` + `mount.ts`）。选择本身仍走 `remote.agentTeams.setEnabled(rootSession, enabled)`。

本插件用复刻体替换了同一个弹层的根面板（`injection/composer-menu.ts` + `ComposerSlider.tsx`），于是宿主那一行和复刻体挤在同一个弹层里。弹层的高度是宿主自己封顶的（`ModelSelect.module.css` 的 `.menu`：`max-height: min(360px, calc(100dvh - 96px))`、`overflow: hidden`），而复刻体的高度预算恰好已经把它填满：

| 组成 | 高度 |
| --- | --- |
| 卡头 30 + 搜索 30 + 面板 196 + 页脚 70 + 卡内 gap 18 | 344 |
| 复刻体 padding 8×2 | 360 |

360 就是上限。加进宿主那一行（`TeamModeToggle.module.css`：`min-height: 34px`）后，弹层内容变成 395px，开关落在 362.5…384.5px —— 整行都在裁切线以下，看得见的是「插件一开，团队协作开关就没了」（issue #3）。带真实字体在 Chromium 里复现：`menuHeight 360 / menuScrollHeight 395 / switchVisible false`。

## 决策

- **保留宿主那一行，只把它的高度买回来**。插件不复制这个开关的任何业务：勾选状态由宿主的 `agentTeam` 投影驱动，点击由宿主自己的 `remote.agentTeams.setEnabled` + 停用确认弹层处理，文案由 `agent-team` 字典提供。插件只负责让它在弹层里真的能点到。
- **额度按行计，走自定义属性**。`composer-menu.ts` 读 `[data-slot="conversation.input.model.options"]`（宿主文档化的可寻址槽锚点，`display: contents`，其元素子节点就是各插件贡献的行），把 `行数 × 40px` 写成复刻体 wrapper 上的 `--bre-host-rows`；样式表里 `.bre-panel-models` 的高度随之变成 `calc(196px - var(--bre-host-rows, 0px))`。没有贡献行时变量为空，196px 原样保留。
- **40px 是常量，不是测量值**。宿主那一行声明 `min-height: 34px`，留 6px 余量即 40px；行数变化时只需相乘。故意不读 `getBoundingClientRect`：这条 reconcile 挂在整页 MutationObserver 上，在打字路径上强制布局是 0007 明确要避免的。
- **高度变化时同帧重排**。宿主卡片在注入之前就算好了 `top`，所以额度首次生效由既有的「pane 变化 → rePlaceInFrame」覆盖；之后如果菜单开着时又有插件注册进来（额度变了），再补一次同帧 `rePlaceInFrame`，避免卡片留着旧高度。
- **不把额度写进合计 360 的其它预算**：只动模型面板这一块的 196px。卡头、搜索框、页脚的尺寸都不变，模型列表因此从 5 行缩到 4 行左右——这是唯一被牺牲的东西。

## 否决的方案

- **插件自己画一个开关**：要重新实现状态读取（`sessions.binding(id).session.projections.faceOf('agentTeam')`）、写入、停用确认弹层与失败提示，才勉强等价；任何一处与宿主不一致（例如停用时不再提示「会停掉共享任务工具」）都是行为退化，而收益只是外观统一。
- **保留宿主行但藏起来、由插件按钮代理点击**：依赖宿主 switch 的 DOM 结构，焦点环落在 `display: none` 的节点上，键盘与无障碍都会坏。
- **无脑把面板缩到 156px**：没有 `conversation.input.model.options` 的合成（旧内核、没装 Agent-Team）会白白少两行模型，且以后多一个贡献行又会被裁。
- **按实测高度铺开**：见上，布局开销与这条路径的调用频率不匹配。

## 影响

- 有宿主选项行时：面板 196px → 156px，弹层合计 354.5px，仍在 360px 上限内（实测 `clippedPx 0`），开关完整可见、可点。
- 没有宿主选项行时：高度与之前逐像素相同。
- 宿主开关的所有语义（子会话不显示、`modelSelection` 未用时停用要确认、失败 toast）原样保留；插件不新增任何文案，因此没有新的 locale 键。
- 弹层底部多出的那一行属于宿主，插件既不改它的样式也不移动它：插件只往 wrapper 上写一个自定义属性。

## 验证

- `tests/composer-menu.spec.tsx` 新增 4 条：一条宿主行 → `40px` 且开关未被隐藏/未被打上 `aria-hidden`、官方弹层元素仍无内联尺寸；两条行 → `80px`；没有行 → 变量为空；行被移除后额度归零；样式表里确实是 `calc(196px - var(--bre-host-rows, 0px))`。
- Chromium 实测（同官方 `.menu` 的 360px 上限 + 官方行的 34px 最小高度）：现状 395px 内容、开关 362.5…384.5px 全在裁切线外；接上 `--bre-host-rows: 40px` 后面板计算值 156px、弹层 354.5px、开关 322.5…344.5px 完整可见。
- `tsc --noEmit`、`check:styles`、`build:client`、`build:host`、`build:types` 与全量 `vitest run`（118 个文件 / 2446 条）通过。
- 未把本工作区装进运行中的宿主做实时页面验证，也未改插件版本号。
