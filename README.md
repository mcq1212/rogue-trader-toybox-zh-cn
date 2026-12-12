# 《行商浪人》百宝袋 2.0.31 简体中文整合包

适用于 Windows 版《战锤 40,000：行商浪人》。实测游戏版本 **1.7.1.2340**，ToyBox **2.0.31**。这是社区整理版，保留上游程序文件，更新简体中文词表。

[下载完整包](https://github.com/mcq1212/rogue-trader-toybox-zh-cn/releases/download/v2.0.31-zh.1/ToyBox-2.0.31-zh-CN.zip)　·　[只下载中文词表](https://github.com/mcq1212/rogue-trader-toybox-zh-cn/releases/download/v2.0.31-zh.1/ToyBox-2.0.31-zh-CN-language.zip)　·　[查看校验值](https://github.com/mcq1212/rogue-trader-toybox-zh-cn/releases/download/v2.0.31-zh.1/SHA256SUMS.txt)

## 先判断你需要哪个文件

- 已装 2.0.31，更新后变回英文。先按 **Ctrl + F10**，点 ToyBox 行里的滑杆图标，打开 **Settings**，滚动到最下方的 **Language**，点击“中文（中国）”旁的 **Select**（语言代码为 `zh-CN`）。想补齐缺译再安装词表包。
- 已装 2.0.31，只想更新汉化。用文件名带 `language` 的词表包。
- 首次安装，或旧版在上述游戏版本中报不兼容。用完整包。游戏自带 Unity Mod Manager，无需额外下载管理器。
- 如果游戏或模组版本不同，请先对照[上游发行记录](https://github.com/xADDBx/ToyBox-RogueTrader/releases)。避免将旧版程序或旧词表直接覆盖到更高版本。

## 安装

1. 退出游戏。将下面整行复制到资源管理器地址栏，按回车。

   ```text
   %USERPROFILE%\AppData\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager
   ```

2. 已有 `0ToyBox0` 文件夹时，先将其备份到模组目录外。Windows 下 `0toybox0` 和 `0ToyBox0` 是同一目录。完整升级时把旧目录移到别处，避免两套文件混用。换词表只需备份 `Localization\zh-CN_lang.json`。
3. 将下载的压缩包解开，把其中的 **0ToyBox0** 文件夹放到上述目录。词表包选择合并文件夹，只替换同名词表。检查文件层级如下。

   ```text
   UnityModManager
   └── 0ToyBox0
       ├── Info.json
       ├── ToyBox.dll
       └── Localization
           └── zh-CN_lang.json
   ```

4. 启动游戏。在主菜单按 **Ctrl + F10**，点击 ToyBox 行的滑杆图标，按上方说明选择简体中文。游戏本身的界面语言也要单独设为简体中文。
5. 如果语言选项未生效，先正常退出游戏。打开 `0ToyBox0\Settings\Settings.json`，备份后将 `"UILanguage": "en"` 改成 `"UILanguage": "zh-CN"`，保留原有逗号并保存。找不到这个文件时，先启动一次游戏再正常退出。

## 翻译范围与还原

对照该版本的英文词表，共有 948 项。其中 944 项有原文，均有中文，另 4 项原文为空。相对原包补齐 86 项，修订 203 项。保留格式参数、快捷键、文件名和标识符。外层管理器、部分编辑器和程序动态生成的文字仍可能是英文。没有改动游戏存档或预设玩法开关。

还原时退出游戏，换回自己备份的文件夹或词表即可。百宝袋自动升级可能覆盖词表，升级后请检查版本。

## 来源与许可

- [ToyBox for Rogue Trader 2.0.31](https://github.com/xADDBx/ToyBox-RogueTrader/releases/tag/v2.0.31) 由 Narria、ADDB 及上游贡献者开发。[上游许可](https://github.com/xADDBx/ToyBox-RogueTrader/blob/v2.0.31/LICENSE.txt)
- [简体中文修订词表 2.1](https://github.com/Mikhailovichi/toybox-rogue-trader-zh-cn/tree/fce0be67b406670f61f2eb8e808594a5721ce1a6/dictionary-localization) 由 mitcheese 维护。仅合并编号和原文均匹配的译文，再按 2.0.31 修订。[词表许可](https://github.com/Mikhailovichi/toybox-rogue-trader-zh-cn/blob/fce0be67b406670f61f2eb8e808594a5721ce1a6/LICENSE.txt)
- 感谢 ohZbs、Kirie、lhr7324925、icls1337、devilmandare、WFMinerva 及其他中文贡献者。
- 词表适配、整合与教程制作由 **6.3astra** 完成，使用 AI 辅助制作。程序和词表沿用 [MIT 许可](LICENSE.txt)。本项目不含游戏本体、存档、个人设置或游戏资源。

