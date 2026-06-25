# xhs-reader-view

读者视角｜小红书笔记 AI 审稿 Skill。

发笔记前，先让 AI 扮演「读者」帮你审稿。这个 Skill 会根据笔记内容自动生成一位虚拟目标读者，模拟 TA 刷到你笔记后的完整心理历程，全程第一人称内心独白，精确标出划走点，并基于「两关六问」模型输出解读报告、改写建议和可视化报告卡。

## 它能帮你做什么

### 01 AI 扮演读者审稿

根据标题、正文和首图，自动生成一位虚拟目标读者：有名字、有年龄、有人设标签。它会完整刷一遍你的笔记，告诉你 TA 在每一段到底怎么想、在哪一句划走、为什么没有点赞或关注。

### 02 两关六问评分体系

每篇小红书笔记都有两个读者：人和机器。

- 第一关 · 读者视角：停不停？读不读？赞不赞？粉不粉？
- 第二关 · 平台视角：过不过审？推不推流？

两关是因果关系：推不推流看的不是你自认为写得好不好，而是前四问里读者的行为信号。

### 03 闭环 SOP

不是只给一个分数，而是形成完整闭环：

```text
解读（听读者怎么说）→ 改写（一键出优化版）→ 再读（同一位读者验收）
```

改完之后不是换个人重新打分，而是让同一位读者再读一遍，你可以直观看到分数和体验变化。

### 04 可视化报告卡

每次解读自动生成可视化报告卡和读者语录卡，包含读者金句、评分、六问结果和关键建议。适合保存复盘，也适合发到创作群里讨论。

## 适合谁

- 发笔记前想知道「读者到底会怎么看」的小红书创作者
- 笔记数据总是不理想、找不到原因的创作者
- 想建立系统性内容自查习惯的认真型博主
- 不适合：公众号文章、短视频脚本或纯多平台合规审核

## 安装

推荐使用 npx 一键安装：

```bash
npx github:PENGLEI8686/xhs-reader-view
```

安装完成后，重启 Codex，或在 Codex app 中使用 **Force Reload Skills**。

如果已经安装过旧版本，可以覆盖安装：

```bash
npx github:PENGLEI8686/xhs-reader-view -- --force
```

如果你不想使用 npx，也可以直接 clone 到 Codex skills 目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/PENGLEI8686/xhs-reader-view.git ~/.agents/skills/xhs-reader-view
```

之后更新：

```bash
cd ~/.agents/skills/xhs-reader-view
git pull
```

## 使用

Ask your AI assistant:

```text
帮我看看这篇小红书笔记，读者会怎么想？
```

然后发来你的笔记标题和正文。有首图的话一起发，能解锁完整六问评分。

You can also explicitly invoke the skill by mentioning:

```text
$xhs-reader-view
```

## 小提示

- 发来标题 + 正文即可解读；附首图可解锁完整评分
- 评分评估的是内容本身的上限，实际流量还受账号权重、发布时间等影响
- 不输出点击率、阅读量等预测数值
- 合规扫描仅供内容自查参考，不构成法律意见

## Files

- `SKILL.md`: Main Skill instructions
- `references/journey-framework.md`: 两关六问评分框架
- `references/examples.md`: 高中低分示例与输出校准
- `references/compliance-kb.md`: 合规与敏感词知识库
- `assets/report-template.md`: 可视化报告卡模板
- `assets/build-script.md`: 报告卡生成脚本说明

## License

MIT
