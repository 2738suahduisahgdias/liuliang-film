# 刘量电影制作 V3

属于「刘量 · AI 视频制作与场景化剪辑技能库」。把原片、文案、录音和配乐编排成逐镜导演表，预演后可查看分轨、剪口和声画复审。支持横版、竖版和三维折叠机动画。三维画面用同一条连续实拍原片驱动内外屏。

[安装技能](#安装) · [查看制作示例](references/电影制作V3.md) · [加入微信群](#刘量-studio-交流群)

## 关于我

我是刘量，大健康创业者，刘量 Studio 开发者。

门店老板每天回答的问题，哪些值得拍成视频？

分享我怎么从顾客的提问里找选题，用 AI 做图文、剪视频，再看后台数据决定下一条拍什么。

## 刘量 Studio 交流群

欢迎带着你想拍的选题、剪到一半的镜头，或者使用技能时遇到的问题来群里聊。

<a href="docs/liuliang-studio-wechat-group.png"><img src="docs/liuliang-studio-wechat-group.png" width="260" alt="微信扫码加入刘量 Studio 交流群，12 月 29 日前有效"></a>

用微信扫码进群，或点击图片查看原图。群二维码在 **12 月 29 日前** 有效。

## 安装

仓库根目录就是技能目录。首次安装到 Codex 时可运行以下命令。

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/2738suahduisahgdias/liuliang-film.git "$HOME/.agents/skills/liuliang-film"
cd "$HOME/.agents/skills/liuliang-film"
```

也可以[下载 ZIP](https://github.com/2738suahduisahgdias/liuliang-film/archive/refs/heads/main.zip)，解压后将包含 `SKILL.md` 的目录命名为 `liuliang-film`，放入客户端技能目录。已有同名技能时，先备份旧版和在制工程，保留对应的代码、素材和回执。请在仓库外为每轮制作新建空目录，避免把原片和制作记录提交到 GitHub。重启客户端后可用 `$liuliang-film` 描述任务。

当前测试环境为 macOS 和 Python 3.12。需要 FFmpeg、ffprobe、系统中文字形及相应字体索引。三维渲染还需要 OpenGL 3.3 和四倍多重采样。在技能目录执行以下命令。

```sh
venv="$HOME/.local/share/liuliang-film/v3"
python3.12 -m venv "$venv"
"$venv/bin/python" -m pip install -r scripts/film_v3/requirements.txt
python3 -B scripts/produce_sources.py --entry
python3 -B scripts/produce_sources.py --music --shortlist 3
python3 -B scripts/panel.py --open
```

监督台默认仅监听本机 18746 端口，可用 `LL_FILM_PORT` 更换端口。项目与源文件副本保存在本机，默认项目目录是 `~/.local/share/liuliang-film/projects`，可设置 `LL_FILM_JOBS`。默认只做本地处理。联网理解与终审需要已登录且可使用 Video Understanding 的 Codex CLI 和本次素材授权。通过 `LL_FILM_REVIEW_MODEL` 选择有该能力的模型。

## 自备素材与核验记录

本包不分发原片、录音、字体、音效或授权素材库。下列资源须从自己有权使用的「刘量 · AI 导演工作台与视频特效动效素材库」及其配套工具取得。将 `LL_FILM_RESOURCES` 指向资源根目录，默认使用 `~/.local/share/liuliang-film/resources`。

| 相对于资源根目录的位置 | 用途 |
| --- | --- |
| `素材库复核/<本次核验目录>/` | 提供原始分类数据、工作台复测、全量目录、核验通过等文件，程序通过 [catalog_check.py](scripts/catalog_check.py) 复核 |
| `effects.json` | 在册效果索引，可用 `LL_FILM_EFFECTS` 指向独立文件 |
| `library/` 和 `刘量导演与动效素材库/local-previews/` | 对应两类登记原件，分别可用 `LIULIANG_LIBRARY_ROOT` 和 `LIULIANG_SFX_ROOT` 指定 |
| `视频规则28章/声音与字体/字体索引.json` | 本机字体文件、字体序号和指纹 |
| `刘量导演与动效素材库/motion-sfx/` | 自动拟音依赖的 sounds、index、local 三份 JSON 和 wav 目录 |

无配套资源时可查曲目、读分镜说明、分析自备参考片。完整制作与涉及在册素材的测试需要上述依赖。缺失、指纹不符或未通过验收时不能交付。

## 制作与验证

阅读 [输入示例、三维机位、真人录音和验收步骤](references/电影制作V3.md) 及 [SKILL.md](SKILL.md)。每轮从空目录开始。设置 `prepareOnly` 可停在预演。所有制作、续做、终审和放行均经 [studio.py](scripts/studio.py)。技术检查不代替实看实听。

从技能目录运行 `python3 -B scripts/produce_sources.py --test`。可用 `LL_FILM_RAW` 指向授权的动态实拍原件，未指定时会跳过该项测试。运行 `python3 scripts/shot.py --help` 查看单镜预演工具，`python3 scripts/check_cut.py 成片.mp4 --require-audio` 可检查音轨和解码。原有检索工具可通过 `YINGXU_ROOT` 指向自备的 webapp 目录。

## 来源与许可

独立仓库从[刘量 · AI 视频制作与场景化剪辑技能库的电影制作目录](https://github.com/2738suahduisahgdias/liuliang-studio/tree/327ced2123a7b0939bd399371a21712b44c5fb31/skills/liuliang-film)拆出。两个仓库分别维护。

本技能采用 [MIT 许可证](LICENSE)。电影制作引擎集成了 Leonxlnx 的 [Cinetic Studio v3.0.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0) 算法、复审页面和曲目检索数据，保留[上游许可](scripts/film_v3/cinetic/LICENSE.txt)。曲目检索仅提供线索，录音和其他第三方素材需单独核实使用范围。
