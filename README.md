# royi-taste

Royi 的话语体系与写作品味。给 Royi 写口播稿、小红书文案、标题时用的 Skill。

改编自 [oil-oil/oil-tone](https://github.com/oil-oil/oil-tone)（MIT），按 Royi 的声音与规则重写。Royi 的共用规则（选题、分镜、风控、封面、分工）见 [royi-rules](https://github.com/Kittenyi/royi-rules)；本仓库只管“说话的样子”。

## 它是什么

一个 Skill，帮 AI 写出像 Royi 自己说的话：自然、直接、像朋友聊天，有个人判断，不编造，没有 AI 味。

核心不只是规则，更是**学习循环**：Muse 给口播稿初稿 → Royi 自己录一遍（按自己的话重新说）→ Muse 对照两版，记下他改了什么 → 下次写得更像他。学到的表达记在 `VOICE.md`。

## 包含什么

```
royi-taste/
├── README.md   # 说明、安装、学习循环
├── SKILL.md    # 话语体系：声音、口播稿、文案、禁用表达、风控、学习循环、完稿检查
└── VOICE.md    # 话语笔记：从 Royi 的实录里学到的表达方式，持续更新
```

## 安装

在 Codex / Claude Code 里：

```
npx skills add Kittenyi/royi-taste
```

或手动：

```
git clone https://github.com/Kittenyi/royi-taste.git
cp -R royi-taste ~/.codex/skills/royi-taste
```

Muse（云端）直接读本仓库最新版。

## 使用

```
用 royi-taste，给这条视频写口播稿初稿。
```

```
用 royi-taste，检查这篇小红书文案。保留事实，删掉 AI 味。
```

写稿前先读 `VOICE.md`，再读 `SKILL.md`。

## 学习循环怎么用

1. Muse 按本 Skill 给口播稿初稿。
2. Royi 自己录一遍，按自己的话重新说，不用照稿念。
3. 把实录稿（实际说的话，或录音转录文字）发给 Muse。
4. Muse 对照初稿和实录稿，把改动记进 `VOICE.md`：改了哪些词、删了哪些句子、加了什么例子、调整了什么结构。
5. 下次写稿，Muse 先读 `VOICE.md`，写得更像他。

实录稿是封闭事实源：只整理他的原话，不编造他没说的案例或数据。

## License

MIT
