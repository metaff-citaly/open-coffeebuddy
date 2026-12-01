# Contribute an app

**English** · [简体中文](CONTRIBUTING.zh-CN.md)

Share your CoffeeBuddy MCP app by adding its source code to `apps/` and opening a pull request (PR). The example below uses a desktop app called **Coffee Menu**. Replace `coffee-menu` with your own app’s folder name.

## 1. Fork the repository and create a branch

Sign in to GitHub, open the repository’s Fork page, select your personal account, and click **Create fork**. [Fork Open CoffeeBuddy](https://github.com/metaff-citaly/open-coffeebuddy/fork)

Clone your fork, replacing `YOUR-USERNAME` with your GitHub username. Create a branch for the submission.

```sh
git clone https://github.com/YOUR-USERNAME/open-coffeebuddy.git
cd open-coffeebuddy
git switch -c add-coffee-menu
```

## 2. Add your app

Create `apps/coffee-menu/` and put your app’s source code and the files needed to run it there. Use `apps/coffee-menu/README.md` to answer four questions.

- What does the app do?
- How do I install and run it? Include a command or first action I can try.
- Which MCP permissions does it need, and why? A menu viewer only needs `devices:read`.
- Which features require a physical machine, and how do I connect my own CoffeeBuddy account through OAuth?

Try the steps in your README before submitting. You can include a screenshot or a short demo. Use placeholders in example configurations and keep real tokens, pairing codes, and personal device information on your machine. [MCP setup guide](docs/mcp.md)

## 3. List your app in both languages

Add the app name, a relative link to its folder, and a one-sentence description to both versions of the app directory. For the first listing, replace the sentence that says no apps are listed yet.

[English directory entry](apps/README.md)

```markdown
- [Coffee Menu](./coffee-menu/) — See which drinks your machine can make with its current beans.
```

[Chinese directory entry](apps/README.zh-CN.md)

```markdown
- [桌面咖啡菜单](./coffee-menu/) — 查看机器用当前咖啡豆可以制作哪些饮品。
```

## 4. Push to your fork

From the repository root, stage your app and the two directory entries, commit them, and push the branch to your fork.

```sh
git add -- apps/coffee-menu/ apps/README.md apps/README.zh-CN.md
git commit -m "Add Coffee Menu app"
git push -u origin add-coffee-menu
```

## 5. Open a pull request

1. On GitHub, open the [Open CoffeeBuddy repository](https://github.com/metaff-citaly/open-coffeebuddy) and click **Compare & pull request**. If the banner is missing, open **Pull requests → New pull request → compare across forks**.
2. Set the **base repository** to `metaff-citaly/open-coffeebuddy` and the **base** branch to `main`. Set the **head repository** to your fork and **compare** to `add-coffee-menu`.
3. Give the PR a title such as `Add Coffee Menu desktop app`. In the description, say what the app does and how someone can try it. Click **Create pull request** to submit.
