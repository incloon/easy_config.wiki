**Use C++ initializer lists as configuration files.** Define the types once. Read at runtime with C++26 static reflection, without field registration, generated code, or a compiler embedded in your application.

**直接用 C++ 初始化列表写配置。** 类型只定义一次，运行时按 C++26 静态反射得到的信息读入。无需注册字段、生成代码或在程序里嵌入编译器。

**[Run the drum machine example / 在线运行鼓点示例](https://godbolt.org/z/vhaMdnPzK)** · [Source / 源码](https://github.com/incloon/easy_config) · [Examples / 示例](https://github.com/incloon/easy_config/tree/main/examples)

In the editor, change `480 / 2` to `480 / 3`. The hi-hat moves from tick 240 to 160. Then set its velocity to `300` and see why it cannot be stored in an `unsigned char` on this target.

把编辑器里的 `480 / 2` 改为 `480 / 3`，观察踩镲从第 240 个 tick 移到第 160 个。再把力度改成 `300`，看看解析器如何拒绝当前平台上 8 位 `unsigned char` 装不下的值。

## Guides / 使用指南

| English | 中文 | Try it / 动手试试 |
| --- | --- | --- |
| [First configuration](https://github.com/incloon/easy_config/wiki/First-configuration) | [快速上手](https://github.com/incloon/easy_config/wiki/快速上手) | [beat.cpp](https://github.com/incloon/easy_config/blob/main/examples/beat.cpp) |
| [Initializer syntax](https://github.com/incloon/easy_config/wiki/Initializer-syntax) | [初始化语法](https://github.com/incloon/easy_config/wiki/初始化语法) | [Numeric comparisons / 数值对照](https://github.com/incloon/easy_config/blob/main/tests/numeric_test.cpp) |
| [Constructing objects](https://github.com/incloon/easy_config/wiki/Constructing-objects) | [构造对象](https://github.com/incloon/easy_config/wiki/构造对象) | [tiles.cpp](https://github.com/incloon/easy_config/blob/main/examples/tiles.cpp) |
| [Safe reloads](https://github.com/incloon/easy_config/wiki/Safe-reloads) | [安全重载](https://github.com/incloon/easy_config/wiki/安全重载) | [reload.cpp](https://github.com/incloon/easy_config/blob/main/examples/reload.cpp) |
| [Writing snapshots](https://github.com/incloon/easy_config/wiki/Writing-snapshots) | [写出快照](https://github.com/incloon/easy_config/wiki/写出快照) | [pipeline.cpp](https://github.com/incloon/easy_config/blob/main/examples/pipeline.cpp) · [pipeline.cfg](https://github.com/incloon/easy_config/blob/main/examples/pipeline.cfg) |

## Before reporting a bug / 提交问题前

[Open an issue](https://github.com/incloon/easy_config/issues/new) with the smallest C++ type and input that reproduce the problem, the compiler version and flags, and the actual and expected results. Replace private values with synthetic data before sharing.

[反馈问题](https://github.com/incloon/easy_config/issues/new)时，请提供能复现问题的最小类型和输入、编译器版本和选项、实际与预期结果。分享前请用虚构数据替换敏感内容。
