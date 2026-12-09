# 书生 IP 运营生图 Skill (`shusheng-ip-ops`)

面向品牌与运营团队的跨平台 AI 生图 Skill。仓库内置**书生 IP 透明底 PNG 正/侧/背三视图（已统一天蓝色发圈与发带）**、**核心视觉红线**与 **L1 / L2 / L3 节日换装分级规范**，可直接导入各类支持 Agent Skills 的 AI 工具（Gemini、Claude Code、Cursor、Codex 等）或配合任意生图工作流使用，输入一句运营场景即可高一致性产出透明底 3D 造型素材。

## 仓库结构

```text
.
├── README.md                                  # 运营使用指南与分级示例
├── docs/
│   └── examples/
│       ├── l1-mid-autumn.png                  # L1 示例：中秋捧月饼
│       ├── l2-spring-festival.png             # L2 示例：春节红袍斗篷提灯笼
│       └── l3-science-lab.png                 # L3 示例：科研白大褂拿烧杯
└── skills/
    └── shusheng-ip-ops/
        ├── SKILL.md                           # Skill 主规范与通用 Prompt 模板
        └── assets/
            ├── shusheng-front.png             # 透明底正视图
            ├── shusheng-side.png              # 透明底侧视图
            └── shusheng-back.png              # 透明底背视图
```

## 三视图参考资产（透明底 PNG）

| 正视图 | 侧视图 | 背视图 |
| :---: | :---: | :---: |
| ![书生正视图](skills/shusheng-ip-ops/assets/shusheng-front.png) | ![书生侧视图](skills/shusheng-ip-ops/assets/shusheng-side.png) | ![书生背视图](skills/shusheng-ip-ops/assets/shusheng-back.png) |

## 核心视觉红线（全场景锁定）

- **比例与材质**：严格二头身 Q 版比例，3D 哑光软胶 / 磨砂黏土质感，柔和棚拍漫反射光与轻盈轮廓光。
- **无手办底座**：角色双脚自然独立站立或做动作，严禁在脚底添加圆盘支架、亚克力底座或展示台。
- **纯哑光无光点眼睛**：深棕渐变虹膜、深色瞳孔与干净哑光眼白，严禁添加白色高光点、星星眼或反光眼神光。
- **发圈与发带统一天蓝**：发髻发圈与右侧飘出的双飘尾统一为同款天蓝色（`#78B7F0`），避免发圈偏青。
- **额前唯一单束碎发**：额头左侧（画面右侧）严格只保留唯一一束完整圆润微卷碎发，严禁分叉或拆成两束。
- **默认透明底 PNG 抠图**：未指定海报背景或环境时，默认输出干净透明底抠图，方便运营直接拖入海报、PPT 或社媒排版。

## L1 / L2 / L3 换装分级与效果示例

| 分级 | 改动范围 | 适用场景 | 实测示例 |
| :--- | :--- | :--- | :---: |
| **L1 轻度配饰（默认推荐）** | 原版米白+天青交领袍 100% 不动，仅加 1–2 件手持道具或轻配饰 | 日常节气、高频社媒配图、表情包 | ![L1 示例](docs/examples/l1-mid-autumn.png) |
| **L2 版型锁定换色/叠穿** | 保留交领右衽与圆扣腰带版型，主题换色/暗纹或外加披风马甲，保留约 10% 天青色锚点 | 春节、周年庆、年度重磅节点 | ![L2 示例](docs/examples/l2-spring-festival.png) |
| **L3 完整主题换装** | 允许更换整套主题服装，但严格锁死头身比、发髻、额前单束碎发、哑光五官与天青色点缀 | 跨界联名、科研发布会、特殊纪念日 | ![L3 示例](docs/examples/l3-science-lab.png) |

**防翻车 3 条硬规则**：
1. **慎用遮头帽**：避免戴把头顶发髻和额前单束碎发完全遮死的大帽子。
2. **道具限额 1–2 件**：聚焦单一核心道具，避免手部变形或遮挡交领腰带结构。
3. **70-20-10 配色法则**：节日主色约 70%、米白/深棕稳住哑光质感约 20%、保留约 10% 品牌天蓝色（`#78B7F0`）。

## 安装与使用

### 方式一：通过 CLI 一键安装

```bash
npx skills add SHAILAB-DESIGN/shusheng-ip-ops --skill shusheng-ip-ops
```

### 克隆仓库

仓库中的 6 张 PNG 资产通过 **Git LFS** 托管，克隆前请先安装 [Git LFS](https://git-lfs.com)，否则拿到的将是文本指针而非图片：

```bash
git lfs install          # 首次使用需执行一次
git clone https://github.com/SHAILAB-DESIGN/shusheng-ip-ops.git
```

### 方式二：手动导入各 AI 平台

- **Gemini / Claude / Cursor / Codex**：将仓库中的 `skills/shusheng-ip-ops/` 文件夹直接导入到对应平台的 Skills 目录即可。
- **其他生图工具（ComfyUI / Midjourney / 通用对话模型）**：直接上传 `skills/shusheng-ip-ops/assets/` 下的三张透明底 PNG 视图作为角色参考图，并套用 `skills/shusheng-ip-ops/SKILL.md` 中的英文锁定 Prompt 模板。

### 运营常用指令示例

- `按 L1 出一个书生中秋捧着月饼微笑的透明底抠图`
- `按 L2 出一个春节朱红暗纹交领袍、外披毛领斗篷、手提红灯笼的拜年造型`
- `按 L3 出一个书生穿白色科研实验服拿烧杯的透明底造型`
- `帮我出张书生在现代书房看全息笔记本的竖版小红书封面图，3:4 比例`

## 许可与版权

**Copyright (c) 2026 SHAILAB-DESIGN. All rights reserved.**

本仓库内容（含规范文本、Prompt 模板、"书生"角色形象及全部示例图片）著作权归
SHAILAB-DESIGN 所有，**未授予任何明示或默示的使用许可**。公开可见不等于授权使用，
不得复制、分发、修改、二次创作或用于模型训练；商业授权请另行联系。

完整条款见 [LICENSE](LICENSE)。
