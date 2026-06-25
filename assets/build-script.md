# 报告卡生成脚本（主路径）

适用于支持执行代码的 Agent 环境。将下方 Python 代码块保存为 `build_report.py`，准备好 `scores.json`，运行生成 `checkup-report.html`（内含完整报告卡 + 3:4 晒图卡，双下载按钮）。脚本只做字符串替换与计算校验，无网络请求、无系统操作。

**核心原则：Agent 只填原始分和文字内容。** 总分、折算、板块分、百分比、状态、颜色、勋章、旅程终点全部由脚本计算。

## 用法

```
python3 build_report.py scores.json <本Skill路径>/assets/report-template.md
```

## scores.json 格式

```json
{
  "note_title": "护肤品用了一堆还是烂脸？可能是你的方法错了！",
  "note_excerpt": "姐妹们！！！我之前也是疯狂买护肤品，什么贵的便宜的都试过，结果脸越来越差",
  "persona": {
    "emoji": "👩",
    "name": "@做功课的小鹿",
    "tags": ["女", "26岁", "护肤进阶期", "刷小红书做功课型"]
  },
  "grade": "C",
  "grade_sub": "标题骗到了我的点击，正文没接住我的期待",
  "share_quote": "前面好歹在认真分享，\n看到'V我'的瞬间，\n信任清零。",
  "questions": [
    {"score": 11, "max": 15, "verdict": "标题戳中我了，\"用了一堆还是烂脸\"说的就是我，点了"},
    {"score": 9,  "max": 15, "verdict": "步骤清单还行，但每步就一句话，越读越觉得没学到东西"},
    {"score": 7,  "max": 15, "verdict": "看到\"V我一对一解答\"我警觉了，不想留言了"},
    {"score": 11, "max": 15, "verdict": "定位清楚，但没看到关注后还能持续拿到什么"},
    {"score": 0,  "max": 25},
    {"score": 3,  "max": 15}
  ],
  "heart": null,
  "bail": {
    "location": "正文第6段",
    "quote": "有什么护肤问题都可以V我，一对一帮你解答💕",
    "monologue": "读到这句我直接划走了——前面建立的信任感瞬间清零，原来是引流。"
  },
  "scan_lines": [
    {"tag": "扫描", "text": "<b>过不过审？</b> ✗ 拦下 · 命中6处高危 🔴红色警报", "level": "hit"},
    {"tag": "命中", "text": "\"一次根除油光\" → 广告法·功效承诺", "level": "info"},
    {"tag": "信号", "text": "<b>推不推流？</b> ✗ 完读信号弱 · 互动信号缺失", "level": "hit"}
  ],
  "top_fix": "把\"V我\"换成评论区互动+系列预告——这一句同时得罪了两关。",
  "downgrade": null,
  "recheck": null
}
```

字段说明：
- `persona`：读者画像。`name` 为小红书风格用户名（@开头），`emoji` 选一个匹配画像的（👩👨🧑‍💻👩‍🍳等），`tags` 3-4个标签
- `grade`：内部代号 S/A/B/C/D（一刷即爆/值得细读/看完就走/中途划走/看都不看），脚本校验与总分一致性
- `grade_sub`：**为这篇笔记量身写的一句读者总评**（不是等级通用判词），如「不难看，但我明天就忘了」——这是中分段卡的截图点
- `note_excerpt`：笔记正文开篇节选（约30-40字，原文照抄），晒图卡顶部的笔记预览用
- `share_quote`：晒图卡主文案。从全部独白里选**最有传播力的一句**，15-30字，能独立成立、有情绪、有画面。**用 `\n` 做设计断行**：拆成2-3行、各行长度接近，在语气停顿处断，不要让排版随机折行
- 一刷即爆（无压级）时脚本自动为总分环加发光与👑皇冠、晒图卡等级名前加冠——无需任何字段
- `questions`：固定6项（停/读/赞/粉/审/推），前4项必填 verdict。纯文本模式：第1项照实填原始分与 max=11、第5项 max=21，脚本自动折算回 15/25，卡面永远百分制
- `heart`：✨心动点——让读者停住心动的那句原文（高分笔记常有）。无则 null。结构同 bail：location/quote/monologue
- `bail`：📍划走点。读者不中途流失则 null。heart 与 bail 可同时存在（先心动后流失的笔记）
- `scan_lines`：3-6行日志，`level` 取 hit(红)/ok(绿)/info(无色)，`text` 可用 `<b>` 加粗问名
- `downgrade`：压级说明（null 或 {"note": "读者那关你过了（…）——因…压至「…」"}）
- `recheck`：再读（null 或 {"delta": 17, "note": "上次第二段就划走了，这次@小鹿读完了"}）

## 脚本源码

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""build_report.py — 读者视角·解读报告卡生成器（含3:4晒图卡）"""
import json, math, re, sys

GRADES = {
    "S": ("一刷即爆", "#1e8e5f", "#edf7f1", 90),
    "A": ("值得细读", "#2472b0", "#edf4fb", 75),
    "B": ("看完就走", "#c0860a", "#fdf6e8", 60),
    "C": ("中途划走", "#c0570a", "#fdf0e8", 40),
    "D": ("看都不看", "#c0392b", "#fdf0ef", 0),
}
ORDER = ["S", "A", "B", "C", "D"]
NOMINAL = [15, 15, 15, 15, 25, 15]


def implied_grade(total):
    for g in ORDER:
        if total >= GRADES[g][3]:
            return g
    return "D"

def status_of(pct):
    if pct >= 72: return ("pass", "✓")
    if pct >= 48: return ("warn", "!")
    return ("fail", "✗")

def main():
    if len(sys.argv) != 3:
        sys.exit("用法: python3 build_report.py scores.json <path>/report-template.md")
    data = json.load(open(sys.argv[1], encoding="utf-8"))
    md = open(sys.argv[2], encoding="utf-8").read()
    m = re.search(r"```html\n(.*?)\n```", md, re.S)
    if not m:
        sys.exit("错误：模板文件中未找到 ```html 代码块")
    html = m.group(1)

    qs = data["questions"]
    # ── 校验一：结构 ──
    if len(qs) != 6:
        sys.exit("错误：questions 必须为6项")
    for i, q in enumerate(qs):
        if i < 4 and not q.get("verdict"):
            sys.exit("错误：第%d问缺少 verdict" % (i + 1))
    if not data.get("share_quote"):
        sys.exit("错误：缺少 share_quote（晒图卡主文案）")
    if not data.get("note_excerpt"):
        sys.exit("错误：缺少 note_excerpt（笔记正文开篇节选）")
    p = data.get("persona") or {}
    if not p.get("name") or not p.get("tags"):
        sys.exit("错误：persona 需含 name 与 tags")
    if data.get("bail") and not data["bail"].get("quote"):
        sys.exit("错误：划走点必须引用原文 quote")
    if data.get("heart") and not data["heart"].get("quote"):
        sys.exit("错误：心动点必须引用原文 quote")

    # ── 计算：永远百分制 ──
    text_only = any(int(q["max"]) != NOMINAL[i] for i, q in enumerate(qs))
    norm = []
    for i, q in enumerate(qs):
        s, mx = int(q["score"]), int(q["max"])
        norm.append(s if mx == NOMINAL[i] else round(s / mx * NOMINAL[i]))
    reader, platform = sum(norm[:4]), sum(norm[4:])
    total = sum(norm)

    # ── 校验二：等级一致性 ──
    grade = data["grade"].upper()
    if grade not in GRADES:
        sys.exit("错误：grade 必须为 S/A/B/C/D")
    imp = implied_grade(total)
    if grade != imp:
        if not data.get("downgrade"):
            sys.exit("错误：总分%d对应「%s」，但 grade 给了「%s」且无 downgrade"
                     % (total, GRADES[imp][0], GRADES[grade][0]))
        if ORDER.index(grade) < ORDER.index(imp):
            sys.exit("错误：压级只能向下")

    label, gc, gb, _ = GRADES[grade]
    dash_total = round(2 * math.pi * 48, 1)
    dash_fill = round(dash_total * total / 100, 1)
    is_s = grade == "S" and not data.get("downgrade")

    rep = {
        "NOTE_TITLE": data["note_title"].strip("《》"),
        "PERSONA_EMOJI": p.get("emoji", "👤"),
        "PERSONA_NAME": p["name"],
        "PERSONA_TAGS": "".join('<span class="tag">%s</span>' % t for t in p["tags"]),
        "PERSONA_TAGS_INLINE": " · ".join(p["tags"]),
        "TOTAL_SCORE": str(total),
        "GRADE_LABEL": label, "GRADE_SUB": data["grade_sub"],
        "GRADE_COLOR": gc, "GRADE_BG": gb,
        "READER_SCORE": str(reader), "PLATFORM_SCORE": str(platform),
        "FIX_LABEL": "🚀 离满分差的那口气" if is_s else "💊 最值得改的一处",
        "TOP_FIX": data["top_fix"],
        "DASH_FILL": str(dash_fill), "DASH_TOTAL": str(dash_total),
        "MODE_LINE": ('<div class="mode-line">📎 本次未含首图 · 评分按可检测内容折算 · 补传可解锁完整解读</div>'
                      if text_only else ""),
        "JOURNEY_END": ('<div class="journey-end broken"><div class="node fail">⊘</div>旅程在这里中断 · 见划走点</div>'
                        if data.get("bail") else
                        '<div class="journey-end done"><div class="node pass">✦</div>旅程完成</div>'),
        "HEART_BLOCK": "", "BAIL_BLOCK": "",
        "RING_CLASS": "crowned" if is_s else "",
        "RING_CROWN": '<div class="crown">👑</div>' if is_s else "",
        "SC_CROWN": '<span class="sc-crown">👑</span>' if is_s else "",
        "NOTE_EXCERPT": data["note_excerpt"],
        "SHARE_QUOTE": data["share_quote"].replace("\n", "<br>"),
        "DOWNGRADE_BLOCK": "", "RECHECK_BLOCK": "",
    }

    for i in range(6):
        s, mx = norm[i], NOMINAL[i]
        pct = round(s / mx * 100)
        st, icon = status_of(pct)
        n = i + 1
        rep["Q%d_STATUS" % n] = st
        rep["Q%d_ICON" % n] = icon
        if i < 4:
            rep["Q%d_SCORE" % n] = str(s)
            rep["Q%d_MAX" % n] = str(mx)
            rep["Q%d_PCT" % n] = str(pct)
            rep["Q%d_VERDICT" % n] = qs[i]["verdict"]

    if data.get("heart"):
        h = data["heart"]
        rep["HEART_BLOCK"] = (
            '<div class="heart-point"><div class="hp-label">✨ 心动点 · %s</div>'
            '<div class="hp-quote">"%s"</div><div class="hp-mono">%s</div></div>'
            % (h["location"], h["quote"], h["monologue"]))
    if data.get("bail"):
        b = data["bail"]
        rep["BAIL_BLOCK"] = (
            '<div class="bail-point"><div class="bp-label">📍 划走点 · %s</div>'
            '<div class="bp-quote">"%s"</div><div class="bp-mono">%s</div></div>'
            % (b["location"], b["quote"], b["monologue"]))
    if data.get("downgrade"):
        rep["DOWNGRADE_BLOCK"] = '<div class="downgrade-note">⚠️ %s</div>' % data["downgrade"]["note"]
    if data.get("recheck"):
        d = int(data["recheck"]["delta"])
        arrow = "↑" if d > 0 else ("↓" if d < 0 else "→")
        note = data["recheck"].get("note", "")
        rep["RECHECK_BLOCK"] = ('<div class="recheck-tag">🔁 再读 %s %+d 分%s</div>'
                                % (arrow, d, (" · " + note) if note else ""))

    cls = {"hit": "hit", "ok": "ok", "info": ""}
    rep["SCAN_LINES"] = "\n".join(
        '      <div><span class="ln-tag">[%s]</span> <span class="%s">%s</span></div>'
        % (ln["tag"], cls.get(ln.get("level", "info"), ""), ln["text"])
        for ln in data["scan_lines"])

    for k, v in rep.items():
        html = html.replace("{{%s}}" % k, v)

    # ── 校验三：占位符零残留 ──
    leftover = sorted(set(re.findall(r"\{\{[A-Z0-9_]+\}\}", html)))
    if leftover:
        sys.exit("错误：未替换的占位符: " + ", ".join(leftover))

    with open("checkup-report.html", "w", encoding="utf-8") as f:
        f.write(html)
    print("已生成 checkup-report.html ｜ %d/100 「%s」｜ 读者 %d/60 ｜ 平台 %d/40 ｜ 晒图卡✓"
          % (total, label, reader, platform))

main()
```
