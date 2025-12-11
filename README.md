# jetbrains-ide-config-
Better performance for Jetbrains IDE

# Windows 11 Dev Drive + JetBrains IDEs Ultimate Performance Setup (2025 Latest)

Make **all** JetBrains IDEs (IntelliJ IDEA, CLion, RustRover, PyCharm, GoLand, WebStorm, PhpStorm, Rider, etc.) instantly faster using Dev Drive — one single config, zero maintenance, works forever.

**Root cause**:  
Dev Drive = ReFS filesystem + Block Cloning + Microsoft Defender Performance Mode (asynchronous scanning)  
→ Extremely optimized for tens of thousands of tiny files (indexes, caches, Git metadata, Local History, etc.)

Pro tip: I personally disable real-time scanning completely on Dev Drive for maximum speed.

## One-Time 30-Second Setup (Works for All Current & Future IDEs)

 Open C:\Users\\YourUsername\idea.properties
 paste these lines:
```properties
# JetBrains family – Dev Drive ultra-fast cache configuration

idea.system.path=D:/AppData/Roaming/JetBrains/${idea.paths.selector}/system
idea.config.path=D:/AppData/Roaming/JetBrains/${idea.paths.selector}/config

 Optional (very minor gain)
# idea.log.path =


 D:/AppData/Roaming/JetBrains/${idea.paths.selector}/log
# idea.plugins.path=${idea.config.path}/plugins
```
Change `D:/DevDrive/JetBrainsCache/` to your own directory


Save exactly as
C:\Users\YourUsername\idea.properties (replace YourUsername with your actual Windows username)
Restart any JetBrains IDE → Done! Works immediately.

Resulting Folder Structure (Fully Automatic)
textD:/DevDrive/JetBrainsCache/
├── IntelliJIdea2025.1/
│   ├── system/
│   └── config/
├── CLion2025.1/
├── RustRover2025.1/
├── PyCharm2025.1/
├── GoLand2025.1/
└── WebStorm2025.1/

Each IDE + each major version gets its own isolated folder → no conflicts ever
After upgrading to 2025.2 → new folder created automatically, old one stays (safe to delete manually)
100% official, no Toolbox hacks, no per-IDE vmoptions, no scripts needed

Recommendation
Just the two lines (system + config) already give you 99 % of the performance benefit.
The other two are optional and barely noticeable.
Enjoy the instant startup and buttery-smooth Git experience!
Happy coding at light speed!


# Windows 11 Dev Drive + JetBrains 全家桶缓存提速方案（2025 最新终极版）

IDEA / CLion / RustRover / PyCharm / GoLand / WebStorm 等利用 Dev Drive 极致性能，永不冲突，版本升级自动适配。

## 一、提速的原因
1. IDE 冷启动或者重新加载索引 -> 读取配置和缓存速度加快
2. IDe 首次索引加速 -> 得益于 ReFS 文件系统,写入更快
3. IDE 内使用 Git 功能加快 Jetbrains Ide 的 git 功能会缓存部分版本信息
4. IDE 内每一个文件到历史版本(不是 Git 版本)
   
核心原因：Dev Drive = ReFS + 块克隆 + Microsoft Defender 性能模式（异步扫描），对大量小文件读写（索引、缓存、插件加载）极端友好。
Ps: 我一般裸奔,直接关闭 DevDrive 磁盘的所有扫描

## 二、设置方法

1. 打开记事本（或者 VS Code、Notepad++ 都行）
2. 复制以下 4 行内容：

```properties
# JetBrains 全家桶 Dev Drive 极速缓存方案
# 文件保存位置：C:\Users\你的用户名\idea.properties

idea.system.path=D:/DevDrive/JetBrainsCache/${idea.paths.selector}/system
idea.config.path=D:/DevDrive/JetBrainsCache/${idea.paths.selector}/config
# IDE Log  效果一般
# idea.log.path=D:/DevDrive/JetBrainsCache/${idea.paths.selector}/log
# IDE 插件 效果一般 
# idea.plugins.path=${idea.config.path}/plugins


## 输出目录如下
每个 IDE 自动分目录，永不冲突
大版本升级后自动新建新文件夹，旧索引保留，可手动删除
完全官方支持，无需 Toolbox、无需改 vmoptions、无需脚本

D:/DevDrive/JetBrainsCache/
├── IntelliJIdea2025.1/
│   ├── system/
│   └── config/
├── CLion2025.1/
│   ├── system/
│   └── config/
├── RustRover2025.1/
│   ├── system/
│   └── config/
├── PyCharm2025.1/
└── GoLand2025.1/


