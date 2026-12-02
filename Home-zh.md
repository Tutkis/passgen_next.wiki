# passgen — 密码生成器

同一套算法的三种形态：

| 形态 | 位置 | 运行方式 |
|---|---|---|
| 网页应用 / PWA | 分支 [`main`](https://github.com/tutkis/passgen_next/tree/main) | [tutkis.github.io/passgen_next](https://tutkis.github.io/passgen_next/) —— 可安装、可离线 |
| Python 命令行 | 分支 [`clip`](https://github.com/tutkis/passgen_next/tree/clip) | `python passgen_cli.py` |
| Rust 命令行 | 分支 [`clir`](https://github.com/tutkis/passgen_next/tree/clir) | [Releases](https://github.com/tutkis/passgen_next/releases) 中的静态二进制 |

不向任何地方发送数据：没有账号、没有统计、没有网络请求。

## 模式

| 模式 | 示例 | 思路 |
|---|---|---|
| `cv` | `QyfuKahuvoh~624` | 「辅音+元音」对、一个符号、三个数字；第 1 个字符与 1–2 个奇数位置大写 |
| `ru` | `Tylyuwecopa!293` | 俄语音节的拉丁转写（「ка-ро-ве」→ `karove`） |
| `zh` | `Huofeijuanzh<004` | 拼音音节（「чжун-го」→ `zhongguo`） |
| `words` | `Slate-Dude-Clock-Bask-Tray-Wheat?928` | 词典短语：6 个单词、一个符号、三个数字；大写只在词首 |
| `random` | `GVt:b./8]2-=zX<G>04Z` | N 个独立随机字符，每个启用的分组至少一个 |

任何模式都可以按目标强度驱动：命令行用 `-b 80`，网页用「最低位数」，
自动匹配长度或单词数。

## 页面

- [模式与强度](Modes)
- [转写表](Transliteration)
- [命令行](CLI)
- [网页应用与离线模式](Web-app)
- [安全说明](Security)
- [English](Home) · [Русская версия](Home-ru)

## 许可

MIT © 2026 Tutkis。`cv` 算法沿用原版
[passgen.exe](https://github.com/realstealer/passgen)。
