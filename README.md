# Cute Cursor

跟着鼠标走的桌面角色光标，支持 Mac、Windows 和 Linux。这个仓库只放打包好的软件、插件和模型，软件里的“检查更新”和“在线下载模型”也从这里下载。

## 致敬原作：Cat Cursor

**这个软件是参考 [bitan paul（@bitan_builds）](https://x.com/bitan_builds) 的作品 [Cat Cursor](https://www.catcursor.space/) 复刻的，不是我的原创想法。**

让一个小角色代替鼠标光标、跟着指针走，调音量时会叫，会对点击、拖动等各种操作作出反应，这些创意和玩法都来自原作，主窗口的展示方式也参考了原作。没有原作，就不会有这个软件。这份创意的功劳属于原作者，在此致以诚挚的敬意和感谢。

原作是付费软件。**如果你喜欢这样的光标，请先去看看原作，并购买正版支持原作者：**

- 原作官网：[catcursor.space](https://www.catcursor.space/)
- 在线试玩：[play.catcursor.space](https://play.catcursor.space/)
- 原作者的帖子：[My cursor has a PURRsonality 🐱](https://x.com/bitan_builds/status/2136065279038029899)

本软件与原作者没有合作关系，也没有得到其授权或认可，请不要把它当成原作或官方版本。转发、介绍本软件时，也请一并注明原作和原作者。

**Credit to the original.** Cute Cursor is a recreation of [Cat Cursor](https://www.catcursor.space/) by [bitan paul (@bitan_builds)](https://x.com/bitan_builds). The idea of a little character that replaces your pointer, makes a sound when you change the volume and reacts to what you do is theirs, not mine, and this app would not exist without their work. Cat Cursor is a paid app: if you like this kind of cursor, please [try the original](https://play.catcursor.space/) and buy it to support its creator. This project is not affiliated with, authorized or endorsed by them. If you share it, please credit the original too.

## 下载 2.22.0

| 电脑 | 下载 |
|---|---|
| Mac，苹果芯片（M1 以后） | [Cute-Cursor-Mac-Apple.zip](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Mac-Apple.zip)，3.2 MB |
| Mac，Intel 芯片 | [Cute-Cursor-Mac-Intel.zip](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Mac-Intel.zip)，3.3 MB |
| Windows 10、11 | [Cute-Cursor-Windows.exe](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Windows.exe)，10.5 MB |
| Windows 7 | [Cute-Cursor-Windows7.exe](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Windows7.exe)，9.0 MB |
| Linux（统信 UOS / Deepin / Debian，amd64） | [Cute-Cursor-Linux-amd64.deb](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Linux-amd64.deb)，70.6 MB；[Cute-Cursor-Linux-amd64.tar.gz](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Linux-amd64.tar.gz)，95.5 MB（免安装） |

Mac 第一次打开时，系统会说无法验证开发者：到“系统设置 → 隐私与安全性”最下面点“仍要打开”。

Linux 安装包：`sudo dpkg -i Cute-Cursor-Linux-amd64.deb`（缺依赖再执行 `sudo apt-get -f install`）；免安装包解压后运行 `./cute-cursor/run.sh`。需要 X11 会话和窗口合成器；Linux 版暂不支持插件，也不支持软件内自动更新。

Windows 7 版需要先安装微软的 WebView2 运行库 109 版（最后一个支持 Windows 7 的版本；没装时软件会弹框提示并打开下载页）。Win7 上没有 DirectComposition：桌面上的角色由网页把画布逐帧交给外壳，再用分层窗口逐像素透明地贴到桌面上，透明和边缘正常；插件悬浮窗在 Win7 上会显示成不透明的小窗（没有透明背景和圆角）。这个版本不支持软件内自动更新。

### 这一版改了什么

- 新插件“创意工坊”：给任何角色改动作、做新动作，给每个动作配声音、台词和特效，自己定什么时候演
- 工坊可以给没有骨骼的 3D 模型绑骨骼：以前只会滑行的角色，绑好以后会迈步、摆手、转身
- 工坊可以给新角色搭专属的打字键盘：配色、怎么召唤出来、用哪个动作，配合“一起打字”1.2.0 使用
- 工坊可以让 AI 来操作：打开开关，把一行命令填进支持 MCP 的 AI 软件就行
- 加密的模型更安全：插件只能换动作，读不到模型文件，也改不了头发、身材这些样子
- 修复 Windows 上一部分自己导入的模型走路时出错、只会滑行的问题
- “一起打字”召唤键盘时，特效边缘柔和淡出，不再被切出一个方框
- “一起打字”1.3.0：输入框上面放不下时，角色站到文字右边跟着走，不再挡住候选框和网址预测
- 修复在 Chrome、Edge 地址栏里打中文，字多了会追上角色、被盖住的问题（Mac）
- 修复插件换成新版以后还在跑旧版、要重开软件才生效的问题
- 修复用完键盘以后，角色有时一直很小的问题
- 创意工坊的标题和 Mac 窗口左上角的按钮对齐
- 官方插件和模型一样加密、签名：改过的装不上，别的插件也读不到它的代码

## 插件

需要软件 2.22.0 及以上。在软件的“插件”页导入 `.ccplugin` 文件（支持 Mac 和 Windows，Linux 版暂不支持）。

- [一起打字 1.3.0](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Plugin-Typing-Buddy.ccplugin)：在输入框里打字时，角色会跑到文字旁边，用自己的方式召唤键盘，跟着文字一边走一边敲；只看按键和文字光标位置，不读取、不保存你写的内容，密码框里不出现
- [创意工坊 2.1.0](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/v2.22.0/Cute-Cursor-Plugin-Workshop.ccplugin)：给任何角色改动作、做新动作，给每个动作配声音、台词和特效，自己定什么时候演；给没有骨骼的 3D 模型绑骨骼；给新角色搭专属的打字键盘；还能让 AI 来帮你做

## 模型

软件本身不带模型。在软件的“模型管理 → 在线下载模型”里点一下就能装，也可以在这里下载 .ccpack 加密角色包，拖进软件窗口。

- [凑企鹅](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/couqie-73453691.ccpack)，2.3 MB
- [大肥鱼](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/dafeiyu-cc456479.ccpack)，3.8 MB
- [奶蛙](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/naiwa-193ce32f.ccpack)，2.0 MB
- [弗洛洛](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/phrolova-a10a9c27.ccpack)，3.4 MB
- [肥糯糯](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/nuonuo-a9a0934a.ccpack)，3.1 MB
- [菲比](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/phoebe-f8830710.ccpack)，2.9 MB
- [菲比 2D](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/phoebe-2d-e7a83d18.ccpack)，2.0 MB
- [钟离](https://github.com/Flowershangfromthebranches/cute-cursor/releases/download/models/zhongli-2632670b.ccpack)，2.3 MB

## 模型使用声明

非公开的个人用途可以随意免费使用。公开使用（发视频、发图、直播、转发等）请署名：模型作者 Flowershangfromthebranches（ https://github.com/Flowershangfromthebranches/cute-cursor ）。禁止收费倒卖、去除署名重新打包或拆解提取模型制作素材二次分发。本声明仅针对模型的二创制作部分（建模、贴图、动作等），角色形象、设定和配音的权利归各自的原版权方所有。

Free for private, personal use. Public use (videos, images, streams, sharing) must credit: Model by Flowershangfromthebranches (https://github.com/Flowershangfromthebranches/cute-cursor). Paid reselling, removing attribution, or extracting model assets for redistribution is prohibited. This covers the derivative model-making work only (modeling, textures, motions). Rights to the characters and voices stay with their original owners.
