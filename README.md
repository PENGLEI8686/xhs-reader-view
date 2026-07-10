# Reader View / 读者视角小红书笔记审稿

[中文](#中文) | [English](#english)

## 中文

读者视角是一款小红书笔记 AI 审稿 Skill。发笔记前，先让 AI 扮演目标读者，完整模拟 TA 刷到你笔记后的心理历程，告诉你哪一句会划走、为什么没有点赞或关注，并基于“两关六问”模型输出解读报告、改写建议和可视化报告卡。

### 它能帮你做什么

- **AI 扮演读者审稿**：自动生成目标读者画像，用第一人称内心独白说出真实阅读反应。
- **两关六问评分体系**：读者视角四问（停不停、读不读、赞不赞、粉不粉）+ 平台视角两问（过不过审、推不推流）。
- **闭环 SOP**：解读 → 改写 → 再读，让同一位读者验收修改后的版本。
- **可视化报告卡**：输出读者金句、评分、六问结果和关键建议，方便保存复盘。

### 适合谁

- 发笔记前想知道“读者到底会怎么看”的小红书创作者
- 笔记数据不理想、找不到原因的创作者
- 想建立系统性内容自查习惯的认真型博主
- 不适合公众号文章、短视频脚本或纯多平台合规审核

### 安装

推荐使用 npx 一键安装：

```bash
npx github:PENGLEI8686/xhs-reader-view
```

安装完成后，重启 Codex，或在 Codex app 中使用 `Force Reload Skills`。

覆盖安装：

```bash
npx github:PENGLEI8686/xhs-reader-view -- --force
```

也可以直接 clone 到 skills 目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/PENGLEI8686/xhs-reader-view.git ~/.agents/skills/xhs-reader-view
```

### 使用示例

```text
使用 $xhs-reader-view，帮我看看这篇小红书笔记，读者会怎么想？
```

```text
发之前帮我检查一下这篇笔记，指出划走点并给改写建议。
```

### 注意

评分评估的是内容本身的上限，实际流量还受账号权重、发布时间、封面质量等因素影响。合规扫描仅供内容自查参考，不构成法律意见。

## English

Reader View is a Xiaohongshu / RedNote note review Skill. Before publishing, it simulates a target reader reading your note, shows the reader’s inner reactions, identifies exact drop-off points, and provides a structured diagnosis based on a “two gates, six questions” framework.

It can also generate rewrite suggestions and run a second-pass review with the same simulated reader after you revise the note.

### What It Helps With

- **Reader simulation**: create a concrete target reader persona and narrate the reading journey in first person.
- **Two-gate, six-question review**: reader gate (stop, read, like, follow) plus platform gate (compliance, recommendation potential).
- **Closed-loop revision**: diagnose, rewrite, then re-read the revised version.
- **Visual report cards**: summarize key quotes, scores, risks, and recommendations for review or discussion.

### Who It Is For

- Xiaohongshu / RedNote creators who want to understand reader reactions before publishing
- Creators whose notes underperform but who cannot identify why
- Bloggers building a systematic content self-review process
- Not for WeChat articles, short-video scripts, or broad multi-platform compliance review

### Installation

Recommended one-line install:

```bash
npx github:PENGLEI8686/xhs-reader-view
```

After installation, restart Codex or use `Force Reload Skills` in the Codex app.

To overwrite an existing installation:

```bash
npx github:PENGLEI8686/xhs-reader-view -- --force
```

You can also clone the repository directly:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/PENGLEI8686/xhs-reader-view.git ~/.agents/skills/xhs-reader-view
```

### Example Prompts

```text
Use $xhs-reader-view to review this Xiaohongshu note from a target reader’s perspective.
```

```text
Before I publish this RedNote post, identify where readers may drop off and suggest revisions.
```

### Note

The score estimates the content’s potential, not guaranteed traffic. Actual performance depends on account authority, timing, cover image, and platform distribution. Compliance checks are for self-review only and are not legal advice.
