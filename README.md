# Chen_skill_collection

Chen_skill_collection 是 Chen 系列 AI Skill 的合集导航仓库。它用于集中管理串口调试、MCU 编译下载、MCU Skill 生成器等 Skill，同时保留每个 Skill 自己的独立 GitHub 主页。

## 背景

随着 Skill 越来越多，如果全部堆在一个仓库里，单个 Skill 的 README、安装说明和版本管理会变得混乱。

本仓库采用“合集导航 + 独立仓库”的方式：

- 大仓库负责分类、导航和统一入口
- 每个 Skill 保持自己的独立仓库和主页
- 大仓库通过 Git submodule 引用各个 Skill
- 用户既可以进入合集浏览，也可以直接安装单个 Skill

这样点进单个 Skill 时，仍然可以回到它自己的仓库主页，而不是只停留在合集仓库的二级文件夹页面。

## Skill 分类

### MCU Skill

#### Chen_mrs_mcu_skill

MounRiver Studio / WCH CH32V/CH32X MCU 编译、重新编译、下载 Skill。

仓库：

```text
https://github.com/705810790/Chen_mrs_mcu_skill
```

安装：

```powershell
帮我安装 https://github.com/705810790/Chen_mrs_mcu_skill.git 的skill
```

#### Chen_embedded_mcu_skill_factory

用于生成 STM32、ESP32、WCH、PlatformIO 等 MCU Skill 的通用工厂模板。

仓库：

```text
https://github.com/705810790/Chen_embedded_mcu_skill_factory
```

安装：

```powershell
帮我安装 https://github.com/705810790/Chen_embedded_mcu_skill_factory.git 的skill
```

### Serial Skill

#### ChenCOM_V1.0

面向 AI 和脚本自动化的跨平台串口调试 Skill。

仓库：

```text
https://github.com/705810790/ChenCOM_V1.0
```

安装：

```powershell
帮我安装 https://github.com/705810790/ChenCOM_V1.0.git 的skill
```

## 项目结构

```text
Chen_skill_collection/
├── README.md
├── MCU_skill/
│   ├── Chen_mrs_mcu_skill/                  # submodule
│   └── Chen_embedded_mcu_skill_factory/     # submodule
└── Serial_skill/
    └── ChenCOM_V1.0/                        # submodule
```

## 克隆合集

普通克隆：

```powershell
git clone https://github.com/705810790/Chen_skill_collection.git
```

包含 submodule 一起克隆：

```powershell
git clone --recurse-submodules https://github.com/705810790/Chen_skill_collection.git
```

如果已经普通克隆，再拉取 submodule：

```powershell
git submodule update --init --recursive
```

## 更新合集中的 Skill

进入某个 submodule 后拉取更新：

```powershell
cd MCU_skill\Chen_mrs_mcu_skill
git pull
```

回到合集仓库提交 submodule 指针：

```powershell
cd ..\..
git add MCU_skill\Chen_mrs_mcu_skill
git commit -m "Update Chen_mrs_mcu_skill"
git push
```

## AI 推荐用法

如果用户只需要某个具体能力，优先安装单个 Skill：

```text
帮我安装 https://github.com/705810790/Chen_mrs_mcu_skill.git 的skill
```

如果用户想查看全部 Chen 系列 Skill，再打开或克隆本合集：

```text
帮我查看 https://github.com/705810790/Chen_skill_collection 里有哪些 skill 可以用
```

## 注意事项

- 本仓库是合集导航，不替代单个 Skill 仓库。
- 单个 Skill 的 README、Issue、版本更新仍然在各自仓库中维护。
- GitHub 页面中进入 submodule 文件夹时会显示一次跳转入口；点击 submodule 名称可以进入独立仓库。
- 如果希望安装 Skill，推荐直接使用单个 Skill 仓库地址。
