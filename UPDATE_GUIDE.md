# 黄皮果更新指南

本指南适用于已经安装过黄皮果，希望覆盖升级到最新版的用户。

## 更新前

1. 退出 Codex，确保宠物精灵图没有被客户端占用。
2. 拉取本仓库最新的 `main` 分支，或下载 GitHub 上最新源码。
3. 确认仓库中存在 `codex-pet/huangpiguo/pet.json` 和 `spritesheet.webp`。

## Windows

在仓库根目录打开 PowerShell，然后运行：

```powershell
git pull origin main

$Source = Join-Path $PWD "codex-pet\huangpiguo"
$Legacy = Join-Path $HOME ".codex\pets\huangpiguo-v2"
$Current = Join-Path $HOME ".codex\pets\huangpiguo"
$Target = if (Test-Path $Legacy) { $Legacy } else { $Current }

New-Item -ItemType Directory -Path $Target -Force | Out-Null
Copy-Item -Path "$Source\*" -Destination $Target -Recurse -Force
```

如果你的旧目录是 `huangpiguo-v2`，上述命令会直接覆盖它，避免设置中同时出现两个黄皮果。

## macOS / Linux

在仓库根目录打开终端，然后运行：

```bash
git pull origin main

source_dir="$PWD/codex-pet/huangpiguo"
if [ -d "$HOME/.codex/pets/huangpiguo-v2" ]; then
  target="$HOME/.codex/pets/huangpiguo-v2"
else
  target="$HOME/.codex/pets/huangpiguo"
fi

mkdir -p "$target"
cp -R "$source_dir"/. "$target"/
```

## 完成更新

1. 重新启动 Codex。
2. 打开 `Settings → Pets`。
3. 选择“黄皮果”或“黄皮果 v2”。
4. 检查待机时是否持续趴睡、悬停时是否站立、左右拖动时是否奔跑。

## 更新后仍显示旧动画

- 完全退出并重新启动 Codex，而不只是关闭设置页面。
- 确认覆盖的是当前选中宠物对应的目录。
- 检查目标目录中的 `spritesheet.webp` 修改时间是否为最新。
- 如果宠物列表中存在两个黄皮果，删除不再使用的旧目录，然后重启 Codex。

## 全新安装

尚未安装过黄皮果的用户无需执行覆盖步骤，直接按照 [README 安装说明](README.md#安装)操作即可。
