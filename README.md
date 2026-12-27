# darktable · Graphite Blue（曜石墨蓝）

一套为 [darktable](https://github.com/darktable-org/darktable) 制作的自定义界面主题：冷石墨色骨架、克制的蓝色强调、统一的模块卡片，以及为中文界面优化的 Noto Sans SC 字体。

![暗房视图](preview-darkroom.png)
![灯箱视图](preview-lighttable.png)

> 上面两张截图来自实际运行的 darktable 5.8.0（Windows）。照片画布仍是中性中灰 `#777777`，没有改动。

---

## 主题规格

| 项目 | 取值 |
|---|---|
| 主题名 | `graphite-blue` |
| 设计代号 | P1 曜石墨蓝 · F1 Noto Sans SC · R2 柔和圆角（10 / 8 / 6 px） |
| 开发 / 验证版本 | darktable **5.8.0**（Windows x64，GTK 3 CSS） |
| 参考的上游样式 | darktable `master` 提交 `45980b6`（2026-12-24）的 `data/themes/darktable.css`，与本机 5.8.0 安装的样式文件忽略换行符后完全一致 |
| 加载方式 | Method B：配置目录 `themes/` 下的独立主题 CSS，通过 `@import` 引入内置 `darktable.css` 后覆盖 |
| 主题文件 | [`graphite-blue.css`](graphite-blue.css)（532 行） |
| 字体 | 界面 `Noto Sans SC`（回退 Microsoft YaHei UI / Microsoft YaHei / Segoe UI / sans-serif）；等宽场景 `Cascadia Mono` / `Consolas`，中文回退 `Noto Sans SC` |

### 配色

| 用途 | 颜色 |
|---|---|
| 窗口底色 / 面板间隔 | `#131518` |
| 模块卡片 | `#1D2126` |
| 控件底色 / 控件井 | `#242A31` |
| 描边 | `#343C46`（悬停 `#44505D`） |
| 主文字 / 次要文字 / 弱文字 | `#E8ECF0` / `#A7B2BE` / `#7E8997` |
| 强调色 | `#5B9DFF`（实际填充源色 `#408AFF`，经 SCREEN 叠加后读作前者） |
| 激活模块头部 | `#232D3C`（卡片底色 + 10% 强调色） |
| 弹窗 / 提示底色 | `#232A31` |
| 照片画布（暗房） | `#777777`（故意保持中灰） |
| 灯箱底色 | `#171A1F` |

完整变量见 `graphite-blue.css` 第 1 节 "Design tokens"。

### 视觉改动概要

- **侧栏与模块卡片**：左右侧栏的 IOP 模块（`#iop-expander`）与库模块（`#plugins_vbox_left > box`）统一为 10 px 圆角卡片 + 1 px 细描边；快捷访问面板（`#basics-box`）也作为一张卡片呈现。
- **激活态**：开启的模块头部叠加淡蓝底色、电源图标变蓝；展开时头部下方出现细分隔线。
- **滑块**：轨道为胶囊形，从原点向当前值填充蓝色，手柄为圆形（需配合 `bauhaus/marker_shape=circle`）。
- **控件**：按钮 / 输入框 / 勾选框统一圆角；输入框为下沉式深色底；页签选中态为蓝色下划线；弹窗、菜单、提示为 8–10 px 圆角并带深色阴影。
- **缩略图**：灯箱及底部胶片带缩略图 6 px 圆角；选中的缩略图用内阴影画深色间隙 + 蓝色环，不产生布局位移；悬浮信息条改为深色半透明（替换原浅灰渐变）。
- **字体全覆盖**：`*` 之外，逐一覆盖了内置 CSS 里显式指定字体的选择器，包括 `#non-flat`（无边框按钮）、`#splashscreen-description` / `#splashscreen-progress`（原 Inter）、`.dt_masks_note label`（原 Roboto + 斜体）、`.dt_monospace`（保留等宽，中文回退 Noto Sans SC）。
- **其他**：模块分组栏选中按钮改为强调色 20% 底色 + 蓝色图标；滚动条为细胶囊；首选项侧栏选中项为强调色左边条 + 淡底。

---

## 安装

### 1. 安装字体

界面字体为 [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)。未安装时会按回退栈落到微软雅黑 UI / Segoe UI，仍可用，但字重与预览图会有差异。

### 2. 放置主题文件

将 `graphite-blue.css` 复制到 darktable 配置目录的 `themes` 子目录（不存在就新建）：

| 系统 | 配置目录 |
|---|---|
| Windows | `%LOCALAPPDATA%\darktable\themes\` |
| Linux | `~/.config/darktable/themes/` |
| macOS | `~/.config/darktable/themes/` |

### 3. 修改 `@import` 路径

文件第 21 行：

```css
@import url("file:///D:/darktable/share/darktable/themes/darktable.css");
```

把它改成你本机 darktable **安装目录**下内置主题文件的实际路径，保留 `file:///` 前缀。常见取值：

- Windows：`file:///C:/Program Files/darktable/share/darktable/themes/darktable.css`
- Linux：`file:///usr/share/darktable/themes/darktable.css`
- macOS（Homebrew）：`file:///opt/homebrew/share/darktable/themes/darktable.css`

### 4. 在首选项中启用

1. **首选项 → 常规 → 主题** 选择 `graphite-blue`（重启 darktable 后列表才会刷新）。
2. 保持以下内置外观开关为**关闭**，避免覆盖主题的卡片与边框样式：
   - 圆角模块标题（`themes/rounded-header=FALSE`）
   - 紧凑模块控件（`themes/condensed=FALSE`）
   - 聚焦模块边框、展开模块边框（`themes/focused-module-border=0`、`themes/expanded-module-border=0`）
   - 强调色（`themes/accent-color=0`）
3. **首选项 → 其他 → 界面** 将滑块手柄形状设为 `circle`（`bauhaus/marker_shape=circle`），重启后生效。
4. 建议关闭"使用系统字体"（`use_system_font=false`），字号设为 `12`（`font_size=12`）。

或者直接编辑配置目录的 `darktablerc-common`（外观开关、主题名）与 `darktablerc`（`bauhaus/marker_shape`）；修改前建议备份这两个文件。

### 5. 生效与微调

- 外部修改 `graphite-blue.css` 后需重启 darktable（主题文件不会热加载）。
- 换配色改第 1 节 `@define-color`；换圆角改第 4–8 节的 `border-radius`；换字体改第 2 节的 `font-family`。
- 不要改动 `darkroom_bg_color #777777`：darktable 要求画布保持中灰，否则会影响对照片明暗与色彩的判断。

---

## 仓库内容

| 文件 | 说明 |
|---|---|
| `graphite-blue.css` | 主题本体（安装用文件，也是唯一需要维护的源文件） |
| `darktable-theme-picker.html` | 设计阶段使用的交互式挑选页：可实时切换 4 套配色、5 种字体、3 档圆角并预览效果（仅浏览器演示，不属于 darktable 主题运行时） |
| `preview-darkroom.png` / `preview-lighttable.png` | 真实运行截图 |
| `LICENSE` | 许可证 |

---

## 兼容性与注意事项

- 仅针对 darktable 5.8.0 验证；主题依赖 darktable 内部 CSS 节点名（如 `#iop-expander`、`#module-header`、`#thumb-back`、`#basics-box` 等），这些名字可能随版本改动，升级后若局部样式失效，请对照新版 `data/themes/darktable.css` 调整选择器。
- `@import` 使用绝对路径，移动 darktable 安装目录后需要同步修改。
- 本主题没有复制或修改 darktable 源码 / 内置 CSS 文件，只在运行时引入并覆盖其样式。
- 截图为 1600 px 宽的降采样版本，原始界面在 100% 缩放下更锐利。

## License

本项目基于 [GNU General Public License v3.0](LICENSE) 发布，详见 `LICENSE` 文件。
