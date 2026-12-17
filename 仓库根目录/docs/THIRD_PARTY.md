# 第三方资源与版本

## PokéFinder

https://github.com/Admiral-Fish/PokeFinder
固定提交 `98e82116b93ea7be5c77d45fcceef230e4cf8033`，GPL-3.0-or-later。
作者声明：Copyright (C) 2017-2024 Admiral_Fish, bumba, EzPzStreamz。
参考 `Core/RNG/LCRNG.hpp`、`Core/Gen3/Generators/StaticGenerator3.cpp`。
`tests/fixtures/lcrng.json`、`tests/fixtures/static3.json` 复制其测试向量；许可在 PokeFinder-LICENSE.txt。
定点采用连续两次调用生成的 Method 1/4 PID 部分。野生普通首发参考 WildGenerator3.cpp 的性格重抽逻辑，不声称完成所有场景消耗模型。
未复制 3genSearch 二进制或 DLL：现有 v2.5.3 readme 未发现明确源码复用许可。

## VBA-M

标准核心来源：https://buildbot.libretro.com/nightly/windows/x86_64/latest/vbam_libretro.dll.zip
下载后固定 SHA-256：`106eaf8dd8a688c2b5fdcf9c511c67dd171d30188daa3336cfca0bf8576f53ab`。
核心自报版本 `VBA-M 2.1.3 115defb`。
对应源码：https://github.com/libretro/vbam-libretro/tree/115defb3a318258ab84746d45258a1aec19d0b4b
源码归档保存在 `vendor/vbam-source.zip`，预览交付随带对应源码归档。
GPL-2.0-or-later，细分版权与依赖声明见源码中的 doc/License.txt、fex/license.txt 及各文件声明。
本项目原样使用核心；不分发 D 盘模拟器。官方 VBA-M 仓库已评估，但 clone 网络失败；采用具备完整 Libretro API 的单一核心。
现有 VBA rerecording r422 确有 Lua，但暂停接口会挂起脚本直到用户恢复，不作为本版标准核心。

## 遭遇资料

https://github.com/Admiral-Fish/EncounterTableGenerator/blob/master/Gen3/encounters.json
只用于核对原版目标/版本事实，数据库为自行编写；没有整体复制该表作为应用数据。
原始抓取仅放 work 中用于核查。

https://github.com/pret/pokeemerald/tree/6794a61d4d2d1efdc5a8002bd0fd05ac2a06f516
只读研究 Random、roamer、faraway_island、地图脚本与结构定义；没有将游戏代码或资产复制进发布程序。
源代码可阅读不代表游戏内容可分发；不打包该仓库。
梦幻原版追逐方向用步数计数取模；seteventmon 在现身/延迟之后，必须测量其他游戏循环的 RNG 消耗。

古老海图历史限制：https://bulbapedia.bulbagarden.net/wiki/Old_Sea_Map
只在日文绿宝石历史发行；汉化版不能仅依据游戏代码、道具或地图宣称合法配信。

## Python / Qt

Python 3.12.12；PySide6 / Shiboken6 6.10.1（LGPL/GPL/商业三选许可，当前按 LGPL 使用动态库）。
随包保留动态 Qt 库，可替换，不禁止用户为调试修改而逆向。
Qt/PySide 对应源代码：https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.10.1-src/
https://download.qt.io/official_releases/qt/6.10/6.10.1/single/
PyInstaller 6.17.0（GPL + bootloader exception）；pytest 9.0.2 仅开发测试。
打包脚本复制安装包内许可文件；具体依赖版本见 requirements-lock.txt。

## 0.3 孵蛋模块
沿用上述 PokéFinder 提交。测试向量 tests/fixtures/egg3.json，物种、特性、性格中文标签与元数据从 Core/Resources/i18n/zh 和 Personal/Gen3 整理，生成 core/gen3data.py。已按全国图鉴重新编排并补充进化根与内部编号。机制对照 Core/Gen3/Generators/EggGenerator3.cpp 以及 https://github.com/pret/pokeemerald 、https://github.com/pret/pokefirered 和 https://github.com/pret/pokeruby 各自的 src/daycare.c。保留原许可文件。

## 0.4 野生遭遇

PokéFinder 沿用上列固定提交、作者和 GPL-3.0-or-later 许可。对照 Core/Gen3/Generators/WildGenerator3.cpp；tests/fixtures/wild3.json 为其野生测试数据。core/wild_data.py 的地点中文名和属性元数据参考其资源，按全国图鉴重排并补译。独立实测向量见 tests/test_wild040.py。

原版地点、等级与槽位按以下项目的 src/data/wild_encounters.json 整理，流程核对 src/wild_encounter.c 与 src/field_player_avatar.c。仅使用机制和分布事实，未打包这些项目的游戏源文件、ROM 或美术资源，不将其标作 PokéFinder 的 GPL 授权内容。

- https://github.com/pret/pokeruby
- https://github.com/pret/pokeemerald
- https://github.com/pret/pokefirered

## 0.4.1 五版现场适配

参考 https://github.com/40Cakes/pokebot-gen3/tree/main/modules/data/symbols 中的 US 符号地址，交叉核对 pret 的三套游戏实现。仅整理地址事实，没有打包符号文件或移植机器人代码。使用本项目已有 VBA-M 接口。
- https://github.com/pret/pokefirered/blob/master/src/wild_encounter.c
- https://github.com/pret/pokeemerald/blob/master/src/wild_encounter.c
- https://github.com/pret/pokeruby/blob/master/include/main.h
- 各项目 src/field_player_avatar.c 的钓鱼任务。游戏脚本、菜单地址和行为可能随汉化补丁变化。

## 0.5.0

核对 PokéFinder 的 EncounterTableGenerator 场景资料与 static3.json 中三组生成向量。参考 pret 三个项目的 daycare.c、roamer.c、丰缘 tv.c、time_events.c 及 global.h。实际汉化版需现场确认。公开发行版使用项目的双色星形图标。
