# Color-Filer: 智能文件夹整理与命名规范

![Version](https://img.shields.io/badge/version-2.1-blue.svg)
![Python](https://img.shields.io/badge/python-3.6+-green.svg)
![License](https://img.shields.io/badge/license-MIT-orange.svg)

> 通过表情符号分类体系和序号补零排序规则，实现直观的视觉化文件管理。

## 🎯 概述

Color-Filer 提供智能文件夹整理和命名规范化能力，支持文件批量重命名、目录结构优化、类型分类归档等任务。

### ✨ 核心特性

- 🎨 **表情符号分类** - 直观的视觉标识（🔴红色/🔧橙色/🟡黄色/🟢绿色/🔵蓝色/🟣紫色）
- 🔢 **序号补零排序** - 自动补零确保正确排序（01, 02... 10, 11）
- 📁 **目录结构优化** - 重命名、创建、重组目录
- 📄 **文件分类归档** - 按类型和主题移动文件
- 🔒 **安全保护** - Dry-Run预演、自动备份、路径验证
- ⚙️ **配置驱动** - 灵活的配置文件支持

## 🚀 快速开始

### 安装

克隆仓库：
```bash
git clone https://github.com/yourusername/color-filer.git
cd color-filer
```

### 基础使用

#### 1. 预览整理（Dry-Run 模式）

```bash
python scripts/organize_workspace.py "目标路径" --dry-run
```

**输出内容**：
- 📊 目录统计（文件总数、目录总数）
- ⚠️ 未使用表情符号的文件数量
- 📋 操作预览（将执行的所有操作）
- 💡 安全检查结果

#### 2. 执行整理

```bash
# 自动备份 + 交互确认
python scripts/organize_workspace.py "目标路径" --rename

# 自动备份 + 自动确认
python scripts/organize_workspace.py "目标路径" --rename --yes
```

#### 3. 使用配置文件

```bash
python scripts/organize_workspace.py "目标路径" --rename --config docmd
```

## 📁 表情符号分类对照表

| 色系 | 表情 | 含义 | 适用场景 |
|------|------|------|----------|
| 🔴 红色 | 🔴🚨🔥❤️🧯 | 核心/警告/紧急 | 主入口、高危操作、高频脚本 |
| 🟠 橙色 | 🟠⚙️🛠️🧰🪛 | 工具/配置/实用 | 通用工具、环境配置、批量处理 |
| 🟡 黄色 | 🟡✏️📝💡📒 | 学习/记录/入门 | 教学示例、草稿、学习笔记 |
| 🟢 绿色 | 🟢✅🟩🌱🧩 | 稳定/完成/可用 | 已验证版本、正式上线、模块组件 |
| 🔵 蓝色 | 🔵💻📚🔍🧠 | 开发/技术/调试 | 编程脚本、技术文档、算法研究 |
| 🟣 紫色 | 🟣✨🧪🚀🧬 | 高级/实验/创新 | 内部测试、优化技巧、创新探索 |
| ⚫⚪ 黑白 | ⚫⚪📦🗄️🧾 | 历史/归档/通用 | 旧版归档、通用模板、存档文件 |

## 📝 文件类型图标

| 扩展名 | 图标 | 类型 |
|--------|------|------|
| .md | 📝 | Markdown 文档 |
| .xlsx/.csv | 📊 | 电子表格 |
| .pdf | 📄 | PDF 文档 |
| .sh/.bat/.py | 🖥️ | 脚本文件 |
| .conf/.ini | ⚙️ | 配置文件 |
| .gz/.zip/.rpm | 📦 | 压缩包 |
| .png/.jpg | 🖼️ | 图片文件 |
| .pem/.key | 🔐 | 证书文件 |
| .mmap | 🧠 | 思维导图 |
| .pptx | 📽️ | 演示文稿 |

## 🔧 配置文件示例

```python
# scripts/docmd_config.py

# 目录重命名映射
DIR_MAPPINGS = {
    '旧目录名': '00-⚫_01_新目录名',
}

# 需要创建的目录
DIRS_TO_CREATE = [
    '01-🔧_01_新目录',
]

# 文件归档映射
FILE_MAPPINGS = {
    '文件名.md': '00-⚫_01_资料包',
}
```

## 📂 项目结构

```
color-filer/
├── assets/                   # 资源文件
│   ├── example_asset.txt     # 示例资源
│   └── index_template.md     # 索引模板
├── references/               # 参考文档
│   ├── api_reference.md      # API 参考手册
│   └── naming_rules.md       # 命名规范详解
├── scripts/                  # 核心脚本
│   ├── organize_workspace.py # 工作区整理主脚本
│   ├── analyze_folder.py     # 目录分析工具
│   ├── rename_files.py       # 文件重命名工具
│   ├── test_security_functions.py  # 安全功能测试
│   ├── docmd_config.py       # DocMD 配置示例
│   └── example.py            # 使用示例
├── SKILL.md                  # 技能定义文件
├── README.md                 # 项目说明
└── .gitignore               # Git 忽略配置
```

## 🔒 安全特性

### 1. Dry-Run 预演模式
- 所有脚本默认为预演模式（`dry_run=True`）
- 仅在明确确认后才执行实际操作
- 预演模式显示所有将要执行的操作

### 2. 路径安全验证
- 拒绝处理系统关键目录
- 禁止路径：`C:\Windows\*`, `C:\Program Files\*`, `/root/`, `/bin/`, `/usr/`
- 建议仅处理用户数据目录

### 3. 自动备份
- 执行批量操作前自动创建备份
- 备份位置：`目标路径_backup_YYYYMMDD_HHMMSS`
- 可选跳过备份：`--no-backup`

### 4. 用户确认机制
- 显示完整操作预览
- 需要用户输入 `y` 确认
- 支持自动确认：`--yes`

## 📖 命令行参数

```bash
python scripts/organize_workspace.py <目标路径> [选项]

选项：
  --dry-run              预演模式（默认）
  --rename               执行实际重命名
  --config <配置名>      使用指定配置文件
  --yes                  跳过确认提示
  --no-backup            跳过自动备份
  --help                 显示帮助信息
```

## 🎨 命名规范

```bash
# 目录命名格式
[表情][序号]_标题

示例：
00-⚫_01_资料包
01-🔧_01_运维技术
02-🔐_01_VPN网络

# 文件命名格式
[图标][序号]_标题.扩展名

示例：
📝_01_Redis数据库详解.md
🖥️_01_系统监控脚本.sh
⚙️_01_nginx配置.conf
```

### 序号补零规则

- ≤ 99 个文件: 2 位 (01, 02... 10, 11)
- ≤ 999 个文件: 3 位 (001, 002... 010, 011)
- > 999 个文件: 4 位 (0001, 0002... 1000)

## 📊 使用示例

### 示例 1：整理笔记目录

```bash
# 预览整理
python scripts/organize_workspace.py "F:\笔记" --dry-run

# 执行整理
python scripts/organize_workspace.py "F:\笔记" --rename --yes
```

### 示例 2：使用自定义配置

```bash
# 创建配置文件 my_config.py
# 定义 DIR_MAPPINGS, DIRS_TO_CREATE, FILE_MAPPINGS

# 使用配置
python scripts/organize_workspace.py "F:\项目" --config my_config
```

### 示例 3：分析目录结构

```bash
python scripts/analyze_folder.py "F:\笔记"
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🔗 相关链接

- [WorkBuddy 文档](https://www.codebuddy.cn/docs/workbuddy/Overview)
- [技能创建指南](https://www.codebuddy.cn/docs/skills)

---

**作者**: WorkBuddy AI  
**版本**: 2.1  
**最后更新**: 2026-03-21
