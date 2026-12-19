[Uploading PUBLISHING.md…]()
# 发布包说明（wwxmc/mod）

本目录是 Exposure 与 ExposurePolaroid 的 Minecraft 26.3 / NeoForge 移植发布包。

## 内容

- `mod/` — GitHub 仓库 [wwxmc/mod](https://github.com/wwxmc/mod) 的内容。
  - 已执行 `git init`，分支为 `main`，并已有一个初始提交。
  - `origin` 已设置为 `https://github.com/wwxmc/mod.git`。
  - **尚未 push**：当前环境没有你的 GitHub 凭据。
  - commit 作者已设置为 `wwxmc <111632144+wwxmc@users.noreply.github.com>`；如果你要换邮箱，可以在 push 前执行：
    ```bash
    git commit --amend --author="wwxmc <你的邮箱>" --no-edit
    ```
- `release/` — 准备上传到 GitHub Releases 的文件，**不属于 Git 仓库**：
  - `exposure-neoforge-26.3-1.9.21.jar`
  - `exposure_polaroid-neoforge-26.3-1.1.6.jar`
  - `RELEASE_EXPOSURE.md`
  - `RELEASE_POLAROID.md`
  - `SHA256SUMS.txt`
  - `LICENSE.md`

## 1. 推送源码到 GitHub

在 `mod/` 目录执行：

```bash
git push -u origin main
```

如果提示认证，请用 GitHub Desktop、GitHub 凭据管理器、PAT 或 SSH 登录。仓库目前是空的，默认分支是 `main`。

## 2. 创建 GitHub Releases

建议按以下顺序创建两个 Release（先 Exposure，后 Exposure Polaroid）：

| Release | Tag | 附件 | Release notes |
| --- | --- | --- | --- |
| Exposure 1.9.21 — Minecraft 26.3 (NeoForge) | `exposure-v1.9.21-26.3` | `release/exposure-neoforge-26.3-1.9.21.jar` | `release/RELEASE_EXPOSURE.md` |
| Exposure Polaroid 1.1.6 — Minecraft 26.3 (NeoForge) | `exposure-polaroid-v1.1.6-26.3` | `release/exposure_polaroid-neoforge-26.3-1.1.6.jar` | `release/RELEASE_POLAROID.md` |

也可以先打 tag 再推送：

```bash
cd mod
git tag exposure-v1.9.21-26.3
git tag exposure-polaroid-v1.1.6-26.3
git push origin --tags
```

如果本机安装了 GitHub CLI，可以这样发 Release（在 `mod/` 目录中执行）：

```bash
gh release create exposure-v1.9.21-26.3 ../release/exposure-neoforge-26.3-1.9.21.jar \
  --title "Exposure 1.9.21 — Minecraft 26.3 (NeoForge)" \
  --notes-file ../release/RELEASE_EXPOSURE.md

gh release create exposure-polaroid-v1.1.6-26.3 ../release/exposure_polaroid-neoforge-26.3-1.1.6.jar \
  --title "Exposure Polaroid 1.1.6 — Minecraft 26.3 (NeoForge)" \
  --notes-file ../release/RELEASE_POLAROID.md
```

也可以直接在 GitHub 网页上创建 Release 并上传附件。可顺手附上 `SHA256SUMS.txt`。

## 3. 发布前测试

发布前请在 Windows 客户端实际进入游戏测试：

- 生成/进入世界，在 Exposure 创造标签里能拿到 Instant Camera 和幻灯片
- 合成 Instant Camera 与各类幻灯片，确认配方解锁正常
- 往相机里装入/取出幻灯片
- 拍照、进入打印冷却、照片生成
- 打开相机控制界面并按 Shift，检查不崩溃
- 检查物品模型状态：普通 / active / selfie / 黑白 / 彩色 / 打印中
- 使用 Exposure 原本的相机、相册等功能，确认与 Polaroid 一起加载没有冲突

发现问题先修，再发布 Release。

## 4. 备注

- 依赖关系：Exposure Polaroid 需要本仓库的 Exposure 26.3 移植版；玩家必须同时安装两个 jar。
- 本仓库只移植 NeoForge，不包含 Fabric。
- 两个模组版本号沿用上游（Exposure 1.9.21、Exposure Polaroid 1.1.6），但构建目标只有 Minecraft 26.3 / NeoForge 26.3.0.119。
- 原始项目为 mortuusars 的 [Exposure](https://github.com/mortuusars/Exposure) 和 [ExposurePolaroid](https://github.com/mortuusars/ExposurePolaroid)，MIT 许可证；本仓库是非官方移植。
- 这个仓库的文件完全由ai整理，我不太会用GitHub
