# 提交应用

[English](CONTRIBUTING.md) · **简体中文**

想分享自己用 CoffeeBuddy MCP 开发的应用，可以把源码放到 `apps/` 目录，再提交一个 Pull Request（PR）。下面以「桌面咖啡菜单」为例。实际操作时，把 `coffee-menu` 换成自己的应用目录名。

## 1. Fork 仓库并创建分支

登录 GitHub，打开仓库的 Fork 页面，选择自己的个人账号，点击 **Create fork**，创建一份自己可以修改的仓库副本。[Fork Open CoffeeBuddy](https://github.com/metaff-citaly/open-coffeebuddy/fork)

将下面的 `YOUR-USERNAME` 换成你的 GitHub 用户名，克隆自己的 Fork，并为本次投稿创建分支。

```sh
git clone https://github.com/YOUR-USERNAME/open-coffeebuddy.git
cd open-coffeebuddy
git switch -c add-coffee-menu
```

## 2. 添加应用源码和说明

创建 `apps/coffee-menu/`，把应用源码和运行所需的文件放进去。在 `apps/coffee-menu/README.md` 里写清楚以下四件事。

- 应用能做什么。
- 如何安装和运行，给出一条可执行的命令或一个可以先试的操作。
- 需要哪些 MCP 权限，以及用途。例如只展示菜单的应用只需 `devices:read`。
- 哪些功能需要连接真机，以及使用者如何通过 OAuth 授权自己的 CoffeeBuddy 账号。

提交前，照着自己的 README 试跑一遍。可以附一张截图或一段演示视频。示例配置使用占位值，真实令牌、配对码和个人设备信息留在本机。[MCP 接入指南](docs/mcp.zh-CN.md)

## 3. 更新中英文应用目录

在两份应用目录中分别添加应用名称、指向应用文件夹的相对链接，以及一句话简介。如果这是目录里的第一个应用，把“首批应用尚未收录”的提示换成应用条目即可。

[英文应用目录条目](apps/README.md)

```markdown
- [Coffee Menu](./coffee-menu/) — See which drinks your machine can make with its current beans.
```

[中文应用目录条目](apps/README.zh-CN.md)

```markdown
- [桌面咖啡菜单](./coffee-menu/) — 查看机器用当前咖啡豆可以制作哪些饮品。
```

## 4. 推送到自己的 Fork

在仓库根目录运行以下命令，将应用和两份目录的改动提交到自己的分支，并推送到 GitHub。

```sh
git add -- apps/coffee-menu/ apps/README.md apps/README.zh-CN.md
git commit -m "Add Coffee Menu app"
git push -u origin add-coffee-menu
```

## 5. 发起 Pull Request

1. 打开 [Open CoffeeBuddy 官方仓库](https://github.com/metaff-citaly/open-coffeebuddy)，点击 **Compare & pull request**。如果没有看到提示条，打开 **Pull requests → New pull request → compare across forks**。
2. 将目标仓库 **base repository** 设为 `metaff-citaly/open-coffeebuddy`，目标分支 **base** 选 `main`。来源仓库 **head repository** 选自己的 Fork，来源分支 **compare** 选 `add-coffee-menu`。
3. 填写标题，例如 `Add Coffee Menu desktop app`，在描述中写明应用的功能和试用步骤，点击 **Create pull request** 即完成投稿。
