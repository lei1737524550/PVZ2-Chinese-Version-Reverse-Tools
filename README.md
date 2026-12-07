# PVZ2 Tools

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android%20%2F%20Termux-3C9D50?style=flat-square)
![PvZ2 CN](https://img.shields.io/badge/PvZ2%20CN-4.1.9%20%2F%204.2.3-blue?style=flat-square)
![Type](https://img.shields.io/badge/Type-Reverse%20Engineering-8957B5?style=flat-square)

<details>
<summary>简体中文</summary>

## 中文

一个面向《植物大战僵尸2》中国版 Android 平台的 Python 逆向工程工具集，专注于游戏资源解析、二进制格式分析、格式转换、资源回包及玩家数据处理。

### 环境与兼容性

- Python 3.13
- 主要开发与测试环境：Android / Termux
- 主要测试游戏版本：PvZ2 4.1.9 / 4.2.3
- 部分 Android 文件访问功能依赖 Shizuku、rish、A Shell 或 Termux

不同游戏版本之间可能存在资源结构、数据地址、MD5 校验值及硬编码参数差异。部分版本相关功能可能需要重新适配，但核心解析逻辑、转换流程及算法仍具有参考价值。

### 项目组成

#### Resource_Tool

游戏资源解包、格式转换与回包工具。

主要处理流程：

```text
SMF / RSLB ↔ RSB ↔ RSG ↔ encrypted RTON ↔ RTON ↔ JSON
```

运行：

```bash
cd Resource_Tool
python main.py
```

查看命令行参数：

```bash
python main.py --help
```

#### Player_Tool

围绕 `pp.dat / pp.json` 提供玩家数据转换、查看及管理功能，包括植物、等级、碎片、PCPID 与相关数据验证。

默认 JSON 工作路径：

```text
PVZ_Json/pp.json
```

运行：

```bash
cd Player_Tool
python main.py
```

查看命令行参数：

```bash
python main.py --help
```

### 当前限制

- PAM 等部分资源格式的转换功能尚未实现。
- 版本相关的地址、MD5、数据结构及参数需要针对具体游戏版本重新验证。
- Android 集成功能取决于设备权限及 Shizuku / rish 等本地环境。
- 本项目不包含游戏本体或商业资源文件。

### 项目结构

```text
PVZ2-Tools/
├── README.md
├── .gitignore
├── Resource_Tool/
│   ├── main.py
│   └── ...
└── Player_Tool/
    ├── main.py
    └── ...
```

[返回顶部](#pvz2-tools)

</details>

---

## English

A Python-based reverse engineering toolkit for the Chinese Android version of Plants vs. Zombies 2 (PvZ2), focused on game resource extraction, binary format analysis, data conversion, resource repackaging, and player data management.

### Environment and Compatibility

- Python 3.13
- Primary development and testing environment: Android / Termux
- Primarily tested game versions: PvZ2 4.1.9 / 4.2.3
- Certain Android file access features require Shizuku, rish, A Shell, or Termux.

Resource structures, data addresses, MD5 checksums, and hardcoded parameters may differ between game versions. Some version-specific features may require adaptation, while the core parsing logic, conversion workflows, and algorithms remain useful as references.

### Project Components

#### Resource_Tool

A toolkit for unpacking, converting, and repacking game resources.

Primary conversion workflow:

```text
SMF / RSLB ↔ RSB ↔ RSG ↔ encrypted RTON ↔ RTON ↔ JSON
```

Usage:

```bash
cd Resource_Tool
python main.py
```

View command-line arguments:

```bash
python main.py --help
```

#### Player_Tool

A toolkit for converting, inspecting, and managing player data in `pp.dat / pp.json`, including plants, levels, seed packets, PCPID, and related data validation.

Default JSON working path:

```text
PVZ_Json/pp.json
```

Usage:

```bash
cd Player_Tool
python main.py
```

View command-line arguments:

```bash
python main.py --help
```

### Current Limitations

- Conversion support for certain resource formats, including PAM, has not yet been implemented.
- Version-specific addresses, MD5 checksums, data structures, and parameters must be revalidated for each target game version.
- Android integration depends on device permissions and local environments such as Shizuku and rish.
- This project does not include the game itself or proprietary game assets.

### Project Structure

```text
PVZ2-Tools/
├── README.md
├── .gitignore
├── Resource_Tool/
│   ├── main.py
│   └── ...
└── Player_Tool/
    ├── main.py
    └── ...
```

[Back to Top](#pvz2-tools)
