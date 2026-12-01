# Eight app ideas for CoffeeBuddy

[English](#english) · [简体中文](#简体中文)

## English

For any idea that brews a drink, show the machine and recipe first. Start only after the user confirms the cup is in place and asks to brew. [MCP setup guide](mcp.md)

### 1. Brew this page · Browser extension

**Why it’s fun**

Highlight a recipe halfway through a coffee blog and ask, “Can my machine make this?” If the author calls for a setting your machine lacks, you get to see what the extension would change before you taste the result.

**How to build it**

Read the selected passage, extract the recipe, and compare it with the machine’s capabilities from `get_device_context`. Show any proposed adjustments in the browser side panel and use `prepare_brew` to preview the adapted recipe.

### 2. Pixel café · AI coffee shop

**Why it’s fun**

Walk into a tiny pixel café and ask the barista for “a drink for a rainy afternoon.” It chalks a name on the specials board, and the drink you order at the pixel counter comes out of the machine beside you.

**How to build it**

Build a single café scene and populate its chalkboard from the connected machine’s available menu. Let the AI give each special a name, map it to a real `recipe_key`, and pass the player’s order to CoffeeBuddy.

### 3. Desktop barista

**Why it’s fun**

A sleepy cat lives in the corner of your screen. Tell it “something lighter today” and it picks up a chalkboard with a suggestion. When your cup is ready, it taps the screen.

**How to build it**

Give a desktop widget a character sprite and a chat box, then use the current beans and menu to suggest a drink. Drive the character’s brewing and serving animations from `get_command_result` so the handoff matches the machine’s report.

### 4. Coffee postcards

**Why it’s fun**

Send a friend a cup called “Rain in Shanghai” with a note about the afternoon you drank it. Their machine makes its own interpretation with the beans they have, and they can send back a photo of how their version turned out.

**How to build it**

Put the drink name, flavor intent, and a personal note in a shareable card. When the recipient opens it, use their own authorized machine’s beans and menu to suggest a local interpretation.

### 5. Flavor detective

**Why it’s fun**

Two friends, one bag of beans, two cups marked A and B. Can the taster spot the one brewed a little hotter, and is it actually the one they prefer? The vote comes before the reveal.

**How to build it**

Prepare two recipes that differ in one supported setting, such as extraction temperature, and show both recipes to the person operating the machine so they can confirm each brew. Randomly assign A and B on a separate tasting screen, then reveal the changed setting after the taster votes.

### 6. Git Brew

**Why it’s fun**

A friend forks your Friday espresso, changes one setting, and sends a pull request saying, “Try mine.” Now `git diff` explains exactly what you’re comparing, and you can settle the discussion over two cups.

**How to build it**

Store each recipe in a readable JSON file and use ordinary Git commits and branches to track variations. A small `git brew` command can read the selected revision and send its recipe to `prepare_brew` for a preview on the connected machine.

### 7. Coffee darkroom

**Why it’s fun**

Photograph a red taillight on a wet street. The app imagines a drink called “Two A.M. at the Red Light” and prints a digital photo card pairing that moment with the recipe you actually brewed.

**How to build it**

Have a vision model use the photo’s colors and mood to name a special and choose a drink from the machine’s available menu. After the brew completes, render the photo, drink name, and recipe summary into a shareable image.

### 8. Brew-time radio

**Why it’s fun**

Your coffee machine hosts a detective serial. Each cup picks up where the last one left off, and when the coffee is ready the host signs off with a cliffhanger. Players can write episodes for each other’s stations.

**How to build it**

Split each episode into short narrated scenes and start playback when the machine reports brewing. On confirmed completion, play a sign-off and bookmark the next unplayed scene for the next cup.

## 简体中文

涉及真机冲煮时，先展示目标机器和配方，等用户确认杯子已放好并要求开始，再启动机器。[MCP 接入指南](mcp.zh-CN.md)

### 1. 这页能冲吗？· 浏览器插件

**好玩在哪**　读咖啡文章时选中一段配方，就能问“我的机器做得出来吗？”如果作者用的某个设置超出了机器能力，你可以先看插件打算怎么改，再尝尝改出来的味道。

**大致做法**　插件提取选中文字里的配方，用 `get_device_context` 读取机器能力并逐项对照。在浏览器侧栏标出建议调整的地方，用 `prepare_brew` 预览适配后的配方。

### 2. 像素 AI 咖啡馆

**好玩在哪**　走进一家像素小店，对吧台说“来一杯适合雨天下午的”。咖啡师转身在黑板上写下今日特调的名字，你在屏幕里点的单，从手边的真机里出杯。

**大致做法**　画一个只有吧台和菜单黑板的小店，让黑板上的饮品取自当前机器的可用菜单。AI 给特调起名，每个名字都对应真实的 `recipe_key`，玩家选好后交给 CoffeeBuddy 准备配方。

### 3. 桌面 AI 咖啡师

**好玩在哪**　屏幕角落住着一只打瞌睡的咖啡猫。你说“今天想喝淡一点”，它就举起小黑板给你推荐。等咖啡真做好了，它才过来敲敲屏幕。

**大致做法**　用桌面小组件承载角色动画和对话框，结合当前豆子与菜单推荐饮品。用 `get_command_result` 返回的机器进度驱动制作和递杯动画。

### 4. 咖啡明信片

**好玩在哪**　把今天喝的咖啡命名为《上海下雨了》，写句话寄给远方的朋友。朋友用自己机器里的豆子做一个当地版本，再回寄一张出杯照，两个人就隔空喝上了“同一杯”。

**大致做法**　把杯名、想表达的风味和留言做成可分享的卡片。收件人打开后，应用通过对方自己授权的机器读取豆子和菜单，推荐一杯当地能做的版本。

### 5. 风味侦探

**好玩在哪**　两个人、一包豆子、两杯只写着 A 和 B 的咖啡。你尝得出哪杯的萃取温度高一点吗？更有意思的是，先选出自己喜欢的那杯，再揭晓它究竟改了什么。

**大致做法**　生成两份仅有一个设置不同的配方，例如只改机器支持的萃取温度，让负责冲煮的人看清配方并逐杯确认。给试喝者的页面随机标记 A、B，等对方投票后再揭晓差异。

### 6. Git Brew · 可以 Fork 的咖啡配方

**好玩在哪**　朋友 Fork 了你的「星期五浓缩」，只调一个参数就发来写着“你试试我这版”的 PR。两个人看一眼 `git diff` 就知道差在哪里，接下来各冲一杯，喝完再聊。

**大致做法**　用易读的 JSON 文件保存配方，直接用 Git 的提交和分支管理不同版本。做一个小命令 `git brew`，读取选定版本的配方，交给 `prepare_brew` 在当前机器上预览。

### 7. 咖啡暗房

**好玩在哪**　随手拍下雨夜路口的一盏红尾灯，得到一杯叫《凌晨两点的红灯》的咖啡。喝完留下一张拍立得风格的照片，底下印着那天真正冲出来的配方。

**大致做法**　让视觉模型从照片的颜色和气氛里取灵感，为特调起名并从机器的可用菜单中选一杯。收到冲煮完成回执后，把原图、杯名和配方摘要排成一张可分享的图片。

### 8. 只在冲煮时播出的电台

**好玩在哪**　你的咖啡机有一档侦探连载，每次做咖啡都接着上回讲。咖啡一好，主播就留个悬念收台。玩家还可以自己写几集，让朋友的咖啡机来播。

**大致做法**　把每集拆成若干段短旁白，机器确认开始冲煮后开播。收到制作完成回执时播放收台词，记下还没播到的片段，留到下一杯继续。
