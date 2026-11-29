# Blue Archive Theme for DeepSeek Harness

把 DeepSeek Harness Web UI 换成《蔚蓝档案 / Blue Archive》基沃托斯风格的持久化主题插件。

## 状态

- 版本：`0.11.1`
- 安装：Harness `plugin_manager` 本地目录安装（profile `desktop`）
- 已验证：JS 语法、manifest、`application: applied`、实机截图逐项比对
- 未验证：设置标题居中、市场页页签（见"已知限制"）

## 特性

| 层 | 内容 |
|---|---|
| 配色 | 71 个 `--dsw-alias-*` 令牌覆盖，浅/深双值（深色为"基沃托斯夜景蓝"） |
| 按钮 | 斜切平行四边形 + 白描边 + 顶部柔光 + 竖向青渐变 + 硬投影；次按钮白板蓝边；危险按钮红渐变 |
| 弹窗 | 18px 圆角、白底、顶部 4px 青条、深蓝柔影；入场有轻微过冲动画 |
| 菜单 / Tooltip | 白底 + 青色描边 + 辉光，文字色显式绑定令牌 |
| 布局 | 会话面板为白色卡片、头部斜切渐变 + 文件夹式白色页签、侧栏右侧圆角 |
| 侧栏导航 | 默认竖排列表；可选底栏模式（图标在上文字在下），与 BA 主界面底部栏同构 |
| 对话 | MomoTalk 双气泡（出站 `#4A8ACB` / 入站 `#4C5B6F`，取样自游戏），右侧小尾巴、入站头像 + 角色名（浅色阿罗娜 / 深色普拉娜） |
| 设置页 | 左侧浅蓝竖栏（选中变白）、虚线分隔、标题前青色细条、开关改为青色圆环单选 |
| 字体 | 内置 BA 字体子集（GB2312 常用字 + ASCII + 标点 + 假名，woff2 内联） |
| 图标 | 文件夹图标替换为 BA 描边语汇（按 `data-icon` 匹配） |
| 动效 | 统一 `cubic-bezier(.3,1.3,.3,1)`，并遵循 `prefers-reduced-motion` |

## 设计来源

| 来源 | 用途 |
|---|---|
| 日服 2026-04 改版真机截图（大厅 / 业务区 / 招募） | 当前版本观感 |
| 游戏内解包 UI 素材（`Common_*`、`Card_*`、`settingTitleBG`） | 精确几何与材质：按钮白边、弹窗顶部青条、tooltip 青边、卡片三角面 |
| [ywhdzrb/BlueArchiveUI](https://github.com/ywhdzrb/BlueArchiveUI) | 素材索引与 QPainter 参数 |
| MomoTalk 截图 | 气泡颜色、圆角、头像与角色名排布 |
| 玩家自制 BA 字体（BlueakaBeta） | 字形还原 |

所有取值都是**从截图或解包素材采样**得到的，不是凭印象调色。

## 分发一致性

插件**完全自包含**，只包含运行所需的文件，不依赖任何外部路径或用户环境：

```
package.json  cordis.patch.yml  index.js  client.js  locale/*.json  icon.svg  README.md
```

- 字体以 woff2 子集内联在 `client.js` 中（`@font-face` + base64），换机器无需安装字体
- 头像以 WebP base64 内联，浅/深两套随 `html[data-ds-theme-source]` 切换
- 代码中不存在绝对路径、`file://`、`localhost` 等硬编码
- 唯一可选外部依赖：若系统另装了完整版 `BlueakaBetaGBK DemiBold`，字体栈会优先使用它（覆盖更多生僻字）；没有也不影响

代价是 `client.js` 约 3 MB（字体子集约 2.3 MB）。若只想要轻量版，可删掉 `@font-face` 段并回退到系统圆体。

## 安装

在 Harness 插件管理器中安装本目录，或使用 Agent 会话中的 `plugin_manager`：

```text
plugin_manager install_bundle <本目录的绝对路径>
```

也可以在 **插件 → 添加插件** 中选择该目录。安装后刷新页面生效。

可选的系统字体（完整字集，覆盖生僻字）：

```powershell
$font = '<你的 font.ttf 路径>'
$dest = "$env:LOCALAPPDATA\Microsoft\Windows\Fonts\BlueakaBetaGBK-DemiBold.ttf"
Copy-Item $font $dest -Force
New-ItemProperty 'HKCU:\Software\Microsoft\Windows NT\CurrentVersion\Fonts' `
  -Name 'BlueakaBetaGBK DemiBold (TrueType)' -Value $dest -Force
```

## 导航布局开关

设置 → 通用 → 侧栏导航 → 「列表 / 底栏」。写入 `localStorage['dsh.ba.navLayout']`，通过 `html[data-ba-nav]` 驱动 CSS；默认竖排。

## 已知限制

- **类名依赖**：规则基于宿主 CSS Module 的语义后缀（如 `_navCell`），哈希前缀变化不影响，但 local 名若被上游重命名会失效。
- **设置标题未居中**：BA 的弹窗标题居中且带黄色下划线，DSH 标题左对齐且右侧有按钮，居中需改动宿主布局。
- **市场页页签**：属于 `dsh-market` 自己的类名，当前未适配成白色页签。
- **细条覆盖不全**：`快捷键`、`侧栏导航`、开关行三类标题结构不同，未加青色细条。
- **字体子集**：仅含 GB2312 常用字，生僻字会回落到系统字体（同一行可能出现轻微字形差异）。

## 许可与素材

- 代码：随仓库分发
- 字体子集：来自玩家自制的 Blue Archive 字体（BlueakaBeta），随插件内联分发
- 头像：来自玩家提供的角色立绘，Base64 内联
- 其余配色与几何参数为对照原作截图与解包素材的**再实现**，未包含官方资源文件
