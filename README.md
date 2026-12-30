# 新消息 · Daily Brief & Tools

一份可以点开读的 Codex 每日简报。先扫标题，有兴趣再看要点、原文和细节。

A lightweight Codex skill for a personal briefing in your language. It checks the last 24 hours of news and finds three GitHub projects worth trying.

## 先点开试试

点标题看要点，再点「看详情」看例子。这里用一条历史新闻和三个项目演示排版。实际生成时会联网查证。

### 新消息

*历史示例 · 2025 年 10 月 7 日 · Python 3.14 发布日*

<details>
<summary><strong>1. Python 3.14 发布，读 .zst 压缩文件少装一个包</strong></summary>

Python 3.14 的标准库加入了 `compression.zstd`。拿到用 Zstandard 压缩的数据集，可以直接在 Python 里读取。

[Python 官方发布说明 · 2025-10-07](https://www.python.org/downloads/release/python-3140/)

<details>
<summary>看详情</summary>

假设你下载了一份很大的 CSV，文件名是 `sales.csv.zst`。现在可以用 `compression.zstd.open` 打开压缩文件，逐行读取，省去先解压出另一份完整文件的步骤。需要 Python 3.14 或更新版本，且当前安装包含 `compression.zstd`。

</details>
</details>

### GitHub 今日值得试

<details>
<summary><strong>2. Superpowers · 让 AI 先复现报错，再改代码</strong></summary>

如果一个 Bug 反复出现，可以让编程助手用 [Superpowers](https://github.com/obra/superpowers) 里的 [systematic-debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md) 先找出触发条件，再查原因。

<details>
<summary>看详情</summary>

试着让它处理一个只在列表为空时才会出错的函数。先写出能复现错误的测试，修好后再验证普通输入。只是拼错了一个变量名的话，直接改更快。

MIT，技能免费，模型用量按服务商规则计算。

</details>
</details>

<details>
<summary><strong>3. Buzz · 把没听懂的英语变成带时间的字幕</strong></summary>

把录音交给 [Buzz](https://github.com/chidiwilliams/buzz)，在电脑上离线转写成字幕，回放时就能直接跳到没听清的那一句。

<details>
<summary>看详情</summary>

先听写一分钟英文，再导出 SRT 字幕，对比一下哪些词单独认识，连起来却没听出来。人名和数字容易转错，记得回听。

MIT，离线模式要先下载语音模型，支持显卡加速，无需付费 API。

</details>
</details>

<details>
<summary><strong>4. OpenRefine · 同一家店写了四种名字，统计前先找出来</strong></summary>

[OpenRefine](https://github.com/OpenRefine/OpenRefine) 可以将拼法相近的店名放在一起，交给你确认是否合并。

<details>
<summary>看详情</summary>

导入 CSV，在店名列选择 Edit cells → Cluster and edit。先核对地址，以免把两家同名分店合并。只有几行数据时，手动修改更快。

BSD 3-Clause，本地清理免费。[分组原理](https://openrefine.org/docs/technical-reference/clustering-in-depth)

</details>
</details>

## 安装和使用

下面的步骤适用于能读取本地技能目录的 Codex。只想试读，点开上面的标题即可。

1. 下载 [项目压缩包](https://github.com/W1lIiamZ/daily-brief-and-tools/archive/refs/heads/main.zip)，解压后找到 [skills/daily-brief-and-tools](skills/daily-brief-and-tools)。
2. 把这个子文件夹整个复制到项目的 `.agents/skills/` 下，或放到用户主目录的 `.agents/skills/` 下供多个项目使用。确认最终路径为 `.agents/skills/daily-brief-and-tools/SKILL.md`。
3. 在支持联网检索的 Codex 中输入以下任意一句。可以换语言、时区和兴趣。

> $daily-brief-and-tools 给我今天的新消息，关注 AI、科技商业和全球市场，按我所在的时区整理。

> $daily-brief-and-tools Just show me three GitHub projects for data analysis, with a five-minute example for each.

## 阅读和费用

- 新闻通常约五条，按重要性增减。GitHub 每期选三个，逐个核对项目说明、费用和适用场景。来源不足时会说明缺口。
- 沿用对话语言和客户端默认字体。支持折叠的界面可以点开两层内容，纯文本界面保留编号，直接追问“展开第 2 条”即可。
- 有历史记录时尽量避开最近七期的重复项目。不会自动安装推荐工具，也不会运行项目代码。
- 技能本身只含说明和界面配置，不需要单独的 API 密钥。联网和模型用量取决于客户端。折叠只改变阅读方式，已经生成的详情仍会消耗用量。
- 想少花用量，可以加一句“这期只写标题、两句要点和来源，追问时再写详情”。
- 默认按需生成。想要每天定时收到，在支持定时任务的客户端另设时间和时区。

[查看完整规则](skills/daily-brief-and-tools/SKILL.md) · [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)
