# 源码与第三方
使用 Python 3.12 x64、PySide6、PyInstaller。把 source 中的源码复制到新目录，从程序 _internal/nds 复制 rng.dll 至 nds，从 _internal/desmume 复制两个动态库到 nds/desmume。从 _internal/nds 复制 host.exe 至 nds 或按下文编译。发行版 source 已预置主引擎 DLL、host.exe、VBA 核心与 GBA 文档，只需要为双屏补齐 desmume 下的两个 DLL。把 docs 复制到源码旁，VBA-M 放在 work/core。运行 python studio.py 或 python -m pytest。打包脚本依赖开发阶段的 vendor 与 work 输入，不能直接在空目录运行。

native-source.zip 解压后在其根目录用 Zig 0.14.1 构建：
```
zig cc -O2 -s nds/host.c -o nds/host.exe
# 然后进入解压后的原生引擎根目录
zig c++ -std=c++23 -O2 -s -I. -ICore/External -shared "@files.txt" bridge.cpp -o rng.dll
```
- [PokéFinder](https://github.com/Admiral-Fish/PokeFinder/tree/98e82116b93ea7be5c77d45fcceef230e4cf8033) GPL-3.0-or-later。使用 Gen4/5、RNG、个人数据、中文表和测试向量。改动包含 C ABI、未压缩头文件、MT 顺序推进、移除翻译链接依赖。原生压缩包内含修改后源码和许可。
- [EncounterTableGenerator](https://github.com/Admiral-Fish/EncounterTableGenerator/tree/aef8b9f4b9c4234fa3b647e32f0b0e7060feb38e) 对应子模块表。进化链辅助来自 [PokéAPI 数据](https://github.com/PokeAPI/pokeapi/blob/master/data/v2/csv/pokemon_species.csv)。
- [py-desmume 0.0.9](https://pypi.org/project/py-desmume/0.0.9/) GPL，模拟器和 Python 绑定源码随附；SDL2 随该运行库提供。GBA 许可证见 THIRD_PARTY.md。
地址定位参考 [DevonStudios LuaScripts](https://github.com/DevonStudios/LuaScripts)，未随包分发脚本。

白色森林居民与草地、水面分布核对 [Bulbapedia White Forest](https://bulbapedia.bulbagarden.net/wiki/White_Forest)。
