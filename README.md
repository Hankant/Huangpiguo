# 黄皮果 · Codex Pet

黄皮果是一只以真实橘猫为原型制作的开源 Codex 宠物。它保留了黄皮果头较小、身体圆润偏胖、大眼睛和高高翘起的环纹尾巴等特征。

当前版本：**v2.1.0**（2026-07-16）。查看[更新说明](CHANGELOG.md)和[更新指南](UPDATE_GUIDE.md)。

![黄皮果动画总览](preview/contact-sheet.png)

## 已完成动画

- 待机时持续趴睡，只有轻微呼吸变化
- 向右移动
- 向左移动
- 挥爪
- 鼠标悬停时保持站立，移开后返回趴睡
- 等待输入（完整打哈欠）
- 工作中（趴下闭眼睡眠）
- 审阅（从趴睡逐步起身并恢复站立）
- 失败/沮丧反应
- 挥爪保持为独立的短暂动作
- 拖动时朝左或朝右奔跑
- 16 个顺时针注视方向

当前发布版使用 Codex v2 宠物精灵图格式。Codex 现有客户端会原生根据拖动方向切换左右奔跑动画；物理鼠标视线跟随是否生效取决于客户端版本。

## 安装

仓库中的 `codex-pet/huangpiguo` 是可直接安装的宠物目录。

### Windows

```powershell
New-Item -ItemType Directory -Path "$HOME\.codex\pets\huangpiguo" -Force
Copy-Item -Path ".\codex-pet\huangpiguo\*" -Destination "$HOME\.codex\pets\huangpiguo" -Recurse -Force
```

### macOS / Linux

```bash
mkdir -p ~/.codex/pets/huangpiguo
cp -R codex-pet/huangpiguo/* ~/.codex/pets/huangpiguo/
```

安装后进入 Codex 的 `Settings → Pets`，刷新宠物列表并选择“黄皮果”。如果没有立即出现，请重启 Codex。

已经安装过旧版？请按[更新指南](UPDATE_GUIDE.md)覆盖原宠物目录，避免同时出现重复版本。

## 文件格式

- `spritesheet.webp`：1536 × 2288、RGBA、8 列 × 11 行
- 单帧尺寸：192 × 208
- 第 0–8 行：标准动画状态
- 第 9–10 行：16 个顺时针注视方向
- `pet.json`：宠物名称、描述、`spriteVersionNumber: 2` 和精灵图路径

## 项目结构

```text
.
├── codex-pet/huangpiguo/
│   ├── pet.json
│   └── spritesheet.webp
├── preview/contact-sheet.png
├── CHANGELOG.md
├── UPDATE_GUIDE.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 许可与说明

代码和仓库文档使用 [MIT License](LICENSE)。黄皮果角色来源于作者的真实猫咪。本项目是社区独立项目，与 OpenAI 不存在隶属或官方合作关系。
