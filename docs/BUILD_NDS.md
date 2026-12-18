# 从源码运行与构建

2026-12-18 修订。下载同一版本的 Source.zip，解压后进入 source 目录。也可使用 Windows 包内的 source 目录。需要 Windows x64、Python 3.12 x64 和 PowerShell。

```powershell
py -3.12 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements-lock.txt
.venv/Scripts/python.exe -m pytest -q
.venv/Scripts/python.exe studio.py
# 退出程序后生成可运行目录
./build_windows.ps1
```

构建结果在 dist 目录。脚本使用随包的运行库。build_release079.ps1 是完整开发目录的历史打包脚本，依赖本地归档。

## 重建 NDS 原生库

使用 Zig 0.14.1。在 source 中运行以下命令。兼容版使用 x86-64 基线指令集。已从本版归档对应的源文件重建，rng.dll 与修复包 SHA-256 完全相同，均为 `cdb8c8f73a932f1a47d79ac1c290ea5d6fabeb30cc0cc988b69a1b5259ef993e`。

```powershell
zig cc -O2 -s nds/host.c -o nds/host.exe
Expand-Archive native-source.zip native
Push-Location native
zig c++ -std=c++23 -O2 -s -target x86_64-windows-gnu -mcpu=baseline -I. -ICore/External -shared '@files.txt' bridge.cpp -o ../nds/rng.dll
Pop-Location
```

## 组件及修改

- [PokéFinder](https://github.com/Admiral-Fish/PokeFinder/tree/98e82116b93ea7be5c77d45fcceef230e4cf8033) GPL-3.0-or-later。使用 Gen4/5、RNG、个人数据、中文表和测试向量。改动包含 C ABI、未压缩头文件、MT 顺序推进、移除翻译链接依赖。原生压缩包内含修改后源码和许可。
- [EncounterTableGenerator](https://github.com/Admiral-Fish/EncounterTableGenerator/tree/aef8b9f4b9c4234fa3b647e32f0b0e7060feb38e) 对应子模块表。进化链辅助来自 [PokéAPI 数据](https://github.com/PokeAPI/pokeapi/blob/master/data/v2/csv/pokemon_species.csv)。
- [py-desmume 0.0.9](https://pypi.org/project/py-desmume/0.0.9/) GPL，模拟器和 Python 绑定源码随附；SDL2 随该运行库提供。GBA 许可证见 THIRD_PARTY.md。
地址定位参考 [DevonStudios LuaScripts](https://github.com/DevonStudios/LuaScripts)，未随包分发脚本。

白色森林居民与草地、水面分布核对 [Bulbapedia White Forest](https://bulbapedia.bulbagarden.net/wiki/White_Forest)。
