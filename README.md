# 赛博食录 · 迷思破解叙事

一个面向编导和创作者的中文 Codex 技能。把一个待定选题放到观众面前，先看他愿意猜什么，再查哪份证据能让他改口。适用于食物、消费、城市、科技与历史等调查故事。

最简单的试法是提前把答案告诉观众。听完「这些圆圈是农田」，他还会追问「沙漠里哪来这么多水？」这样的选题值得继续。

## 安装到当前项目

在想使用技能的项目根目录运行。下面的命令取回当前主分支，目标目录应当尚不存在。

```sh
mkdir -p .agents/skills
git clone --depth 1 --branch main https://github.com/CNingPIca/saiboshilu-mystery.git .agents/skills/saiboshilu-mystery
```

需要固定版本时，从 [GitHub Releases](https://github.com/CNingPIca/saiboshilu-mystery/releases) 选择对应标签下载源码，解压后将含有 SKILL.md 的目录命名为 saiboshilu-mystery，放到项目的 .agents/skills/ 下。重开项目会话，输入 `$saiboshilu-mystery`。技能本身只含文档和界面配置，不需要安装脚本依赖。

## 试一次

> $saiboshilu-mystery 我有两张相隔十年的老地图。旧图有一条叫「桥南街」的小路，新图找不到了。现在只许用这两张图。帮我判断能不能做一期，给一个不夸大的标题、第一帧和下一件值得查的东西。

也可以把旧稿直接交给它。

> $saiboshilu-mystery 找出观众第一次不再需要继续看的地方。保留我已有的事实，重新安排开头一分钟。不要虚构采访。

## 文件

- [创作方法](SKILL.md) 说明如何筛选、设计调查、处理证据不足。
- [从反常到生活里的疑问](references/audience-story.md) 练习封面与标题的分工、后半程多线收束和口播冷幽默。
- [正片文案与后期制作](references/production.md) 包含栏目正片时间表、商单安排、画面配比和导出自查清单。
- [Christophe 拉片记录](references/christophe.md) 收录 24 张封面的观察与 8 支片前两分钟的分段分析，含 60 个分段时间链接。
- [迁移练习](references/fieldwork.md) 用虚构材料演示哪些发现适合短片，哪些值得往下追，哪些应该先放下。

案例来自公开作品的独立分析。链接指向原作者频道和影片，仓库不含原片、封面图片或整段字幕。
