# dsh-claude-pet

DeepSeek Harness 的一个插件：在界面角落放一只桌宠。她会眨眼，思考时举起放大镜，让 agent 干活时握着羽毛笔写字；主窗口最小化之后，留在桌面上。

- 当前版本：**0.5.8**
- 兼容：DSH **>=0.2.0**
- 三种 Claude 形象（Q 版 / 青年版 / 成年版），可把形象绑定到推理强度
- 仓库：<https://github.com/JERRY-hub26/dsh-claude-pet>

## 先看图

![封面：同一个她，三种样子，三套完整动作](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/cover.png)

![液体玻璃设置页：顶部预览、形象瓦片、玻璃效果强度滑杆](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/settings-page.png)

![液体玻璃气泡特写：彩色网页内容透过气泡被磨砂折射](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/bubble-glass-hero.png)

![碎碎念气泡四档玻璃强度：0 / 35 / 65 / 100](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/bubble-glass.png)

![Q 版 / 青年版 / 成年版，四套状态](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/forms.png)

![桌面浮窗：最小化后她留在桌面上](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/desktop-greeting.png)

![右键菜单只有两项](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/desktop-menu.png)

![手机上长按 0.55 秒出菜单](https://raw.githubusercontent.com/JERRY-hub26/dsh-claude-pet/main/docs/screenshots/phone.png)

完整图集与动图见仓库 README：<https://github.com/JERRY-hub26/dsh-claude-pet#readme>

## 从哪一页开始

| 你想做的事 | 看这一页 |
|---|---|
| 装上、确认能用 | [[安装]] |
| 改名字、大小、位置、开关、玻璃强度 | [[设置]] |
| 用桌面浮窗，或它不显示 | [[桌面浮窗]] |
| 换形象，或让推理强度决定形象 | [[形象与动作]] |
| 查余额 / 为什么显示不支持 | [[余额查询]] |
| 报错、没反应、装不上 | [[常见问题]] |
| 改代码、发版 | [[开发与发版]] |
| 每个版本改了什么 | [[更新记录]] |

## 0.5.8：iOS / Android 优化

长按菜单、`visualViewport` 软键盘避让、左右边缘气泡翻转、贴顶时改到下方显示、关闭按钮 44px 热区、输入框 16px 防缩放；移动端图标题改为「移动端，也能顺手用」。

## 0.5.7：移动端图修正

移动端效果图按 **390×844** 等比，宠物按 **34vw** 上限比例展示，避免手机画面拉伸。

## 0.5.6：图集与简介更新

0.5.6 重做了封面、形象与动作、桌面浮窗、右键菜单、手机截图，新增碎碎念气泡的液体玻璃特写与四档强度对比；简介统一为「液体玻璃（0–100，含 SVG 折射，0 关闭；形象本身不是玻璃）」。

## 液体玻璃

设置页卡片和网页里的碎碎念气泡使用同一档 **0–100 强度** 的液体玻璃：磨砂、饱和度、高光、细边线，外加 SVG 位移折射；强度 0 即关闭，默认 65。浅色主题会自动换成奶油玻璃；系统开启「减少透明度」或「高对比度」时退回实底。

形象本身不是玻璃。桌面浮窗里的气泡只能做静态玻璃质感（半透明、内高光、细边线），因为独立透明窗口无法折射 Windows 桌面。

## 三个事实

1. **不接模型。** 台词、动作、眨眼节奏都在本地写死，插件不发送任何会话内容。
2. **只有两处联网。** 首次使用桌面浮窗时下载一次 Electron；你主动点「查看余额」时请求余额接口。
3. **只读一次凭据。** 只有点「查看余额」时会读 `DEEPSEEK_API_KEY`，其余时间不碰。

## 素材说明

插件使用的人物形象素材来自网络，原作者不详，相关权利归原作者所有；这些素材不在代码的 MIT 许可范围内。如果你是原作者或权利人、不希望素材被使用，请开 issue 联系删除或替换。

## 支持与反馈

问题、想法、想改的台词，开 issue 就行：<https://github.com/JERRY-hub26/dsh-claude-pet/issues>
