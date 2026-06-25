# 可视化解读报告卡模板

报告卡 HTML 模板，单文件含两个产物：**完整报告卡**（页面主体，阅读与存档）和 **3:4 晒图卡**（隐藏渲染，专为社交传播设计，1080×1440 输出）。右下角两个保存按钮分别导出。

**优先使用主路径**：按 `assets/build-script.md` 用脚本生成。仅当环境不支持执行代码时，使用文末「手动替换模式」。卡片设计是品牌资产，不得重新设计或改写样式。

## 占位符说明

| 占位符 | 含义 |
|--------|------|
| `{{NOTE_TITLE}}` | 被解读笔记的标题 |
| `{{PERSONA_EMOJI}}` `{{PERSONA_NAME}}` `{{PERSONA_TAGS}}` `{{PERSONA_TAGS_INLINE}}` | 读者emoji/用户名/标签组/内联标签 |
| `{{TOTAL_SCORE}}` `{{DASH_FILL}}` `{{DASH_TOTAL}}` | 总分与圆环数值 |
| `{{GRADE_LABEL}}` `{{GRADE_SUB}}` | 等级名与**量身定制的读者总评**（不是通用判词） |
| `{{GRADE_COLOR}}` `{{GRADE_BG}}` | 等级颜色（见颜色表） |
| `{{SHARE_QUOTE}}` | 晒图卡主文案：最有传播力的一句读者话 |
| `{{MODE_LINE}}` `{{DOWNGRADE_BLOCK}}` `{{RECHECK_BLOCK}}` | 未含首图提示/压级说明/再读标签 |
| `{{RING_CLASS}}` `{{RING_CROWN}}` `{{SC_CROWN}}` | 一刷即爆专属：总分环发光类名(crowned)/环顶皇冠/晒图卡等级前皇冠（其余等级为空） |
| `{{NOTE_EXCERPT}}` | 笔记正文开篇节选（约30-40字，晒图卡预览用） |
| `{{READER_SCORE}}` `{{PLATFORM_SCORE}}` | 两关板块分（恒 /60 与 /40） |
| `{{Qn_STATUS}}` `{{Qn_ICON}}` `{{Qn_SCORE}}` `{{Qn_MAX}}` `{{Qn_PCT}}` `{{Qn_VERDICT}}` | 第n问状态/图标/分值/判词（verdict仅n=1-4；STATUS/ICON全6问，供晒图卡迷你条使用） |
| `{{JOURNEY_END}}` | 旅程终点节点（✦完成 / ⊘中断，脚本按划走点自动判定） |
| `{{HEART_BLOCK}}` `{{BAIL_BLOCK}}` | ✨心动点 / 📍划走点 高亮框（无则为空） |
| `{{SCAN_LINES}}` `{{FIX_LABEL}}` `{{TOP_FIX}}` | 扫描日志 / 药方框标签（随等级切换）/ 最值得改的一处 |

## 颜色对照表

| 等级 | 代号 | GRADE_COLOR | GRADE_BG |
|------|------|------------|----------|
| 一刷即爆 | S | #1e8e5f | #edf7f1 |
| 值得细读 | A | #2472b0 | #edf4fb |
| 看完就走 | B | #c0860a | #fdf6e8 |
| 中途划走 | C | #c0570a | #fdf0e8 |
| 看都不看 | D | #c0392b | #fdf0ef |

## HTML 模板代码

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>读者视角·笔记解读报告</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Noto Sans SC", "Helvetica Neue", sans-serif;
    background: #f0eeeb;
    display: flex; flex-direction: column; align-items: center;
    padding: 24px 16px 80px;
    color: #2d2d2d;
    -webkit-font-smoothing: antialiased;
  }
  .card { width: 440px; background: #fffefa; border-radius: 16px; overflow: hidden; border: 1px solid #e8e4de; }
  .header { background: #faf8f5; border-bottom: 1px solid #e8e4de; padding: 26px 28px 22px; text-align: center; }
  .avatar { width: 52px; height: 52px; border-radius: 50%; margin: 0 auto 12px; display: block; border: 2px solid #e8e4de; }
  .header h1 { font-size: 17px; font-weight: 600; letter-spacing: 1px; color: #1a1a1a; }
  .note-title { font-size: 12px; color: #999; margin-top: 6px; max-width: 320px; margin-left: auto; margin-right: auto; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .persona { padding: 13px 28px 14px; border-bottom: 1px solid #f0eeeb; text-align: center; }
  .persona .p-label { font-size: 10px; color: #b5ada0; font-weight: 600; letter-spacing: 4px; }
  .persona .p-name { font-size: 14.5px; color: #1a1a1a; font-weight: 700; margin-top: 5px; }
  .persona .p-tags { margin-top: 7px; display: flex; justify-content: center; gap: 5px; flex-wrap: wrap; }
  .persona .tag { font-size: 10.5px; color: #777; background: #faf8f5; border: 1px solid #eae6e0; border-radius: 11px; padding: 2px 9px; }
  .score-section { padding: 22px 28px 18px; text-align: center; position: relative; }
  .score-ring { margin: 0 auto 12px; width: 110px; height: 110px; position: relative; }
  .score-ring svg { transform: rotate(-90deg); }
  .score-ring .track { fill: none; stroke: #eae6e0; stroke-width: 7; }
  .score-ring .fill { fill: none; stroke: {{GRADE_COLOR}}; stroke-width: 7; stroke-linecap: round; }
  .score-num { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 34px; font-weight: 700; color: #1a1a1a; }
  .score-num span { font-size: 13px; font-weight: 400; color: #aaa; }
  .grade-badge { display: inline-block; padding: 5px 18px; border-radius: 20px; font-size: 13px; font-weight: 600; color: {{GRADE_COLOR}}; background: {{GRADE_BG}}; border: 1px solid {{GRADE_COLOR}}20; }
  .grade-sub { font-size: 12px; color: #777; margin-top: 9px; padding: 0 14px; line-height: 1.6; }
  .grade-sub::before { content: "🗣 "; }
  .mode-line { font-size: 11px; color: #b0a89c; margin-top: 6px; }
  .downgrade-note { font-size: 11px; color: #c0392b; margin-top: 8px; padding: 0 20px; line-height: 1.6; }
  .recheck-tag { font-size: 11px; color: #888; margin-top: 8px; }
  .score-ring.crowned .fill { filter: drop-shadow(0 0 6px {{GRADE_COLOR}}99) drop-shadow(0 0 14px {{GRADE_COLOR}}40); }
  .score-ring .crown { position: absolute; top: -17px; left: 50%; transform: translateX(-50%); font-size: 23px; filter: drop-shadow(0 2px 4px rgba(168,127,47,.45)); }
  .body { padding: 0 28px 24px; }
  .section-head { display: flex; align-items: center; gap: 8px; margin: 24px 0 16px; }
  .section-head .tick { width: 4px; height: 15px; border-radius: 2px; }
  .section-head .name { font-size: 14.5px; font-weight: 700; color: #1a1a1a; letter-spacing: 1.5px; }
  .section-head .pts { margin-left: auto; font-size: 13px; font-weight: 700; color: #555; }
  .section-head .pts span { font-size: 11px; font-weight: 400; color: #bbb; }
  .journey { position: relative; padding-left: 30px; }
  .journey::before { content: ""; position: absolute; left: 10px; top: 8px; bottom: 12px; width: 2px; background: #eae4de; }
  .step { position: relative; padding-bottom: 20px; }
  .step .node { position: absolute; left: -30px; top: 0; width: 22px; height: 22px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; background: #fffefa; border: 2px solid; }
  .node.pass { border-color: #1e8e5f; color: #1e8e5f; }
  .node.warn { border-color: #d4a843; color: #b8860b; }
  .node.fail { border-color: #c0392b; color: #c0392b; }
  .step .row { display: flex; align-items: baseline; gap: 7px; }
  .step .q { font-size: 14.5px; font-weight: 700; color: #1a1a1a; }
  .step .metric { font-size: 11px; color: #999; }
  .step .s { font-size: 13px; font-weight: 700; color: #444; margin-left: auto; }
  .step .s span { font-size: 11px; font-weight: 400; color: #bbb; }
  .step .bar-bg { height: 6px; background: #f0eeeb; border-radius: 3px; overflow: hidden; margin: 7px 0 6px; }
  .step .bar-fill { height: 100%; border-radius: 3px; }
  .bar-fill.pass { background: #1e8e5f; }
  .bar-fill.warn { background: #d4a843; }
  .bar-fill.fail { background: #c0392b; }
  .step .verdict { font-size: 12px; color: #777; line-height: 1.7; }
  .step .verdict::before { content: "「"; color: #ccc; }
  .step .verdict::after { content: "」"; color: #ccc; }
  .journey-end { position: relative; padding-bottom: 2px; font-size: 12px; font-weight: 700; }
  .journey-end .node { width: 18px; height: 18px; left: -28px; font-size: 10px; }
  .journey-end.done { color: #1e8e5f; }
  .journey-end.broken { color: #c0392b; }
  .heart-point { margin-top: 18px; border: 1px solid #bfe3cd; border-left: 3px solid #1e8e5f; background: #f0f9f3; border-radius: 10px; padding: 12px 14px; }
  .heart-point .hp-label { font-size: 12px; font-weight: 700; color: #1e8e5f; letter-spacing: 1px; margin-bottom: 7px; }
  .heart-point .hp-quote { font-size: 12px; color: #555; background: #fffefa; border: 1px solid #d8eee0; border-radius: 6px; padding: 6px 10px; margin-bottom: 7px; }
  .heart-point .hp-mono { font-size: 12px; color: #2f6b4a; line-height: 1.7; }
  .bail-point { margin-top: 18px; border: 1px solid #f0c8be; border-left: 3px solid #c0392b; background: #fdf3f0; border-radius: 10px; padding: 12px 14px; }
  .bail-point .bp-label { font-size: 12px; font-weight: 700; color: #c0392b; letter-spacing: 1px; margin-bottom: 7px; }
  .bail-point .bp-quote { font-size: 12px; color: #555; background: #fffefa; border: 1px solid #f0e0da; border-radius: 6px; padding: 6px 10px; margin-bottom: 7px; }
  .bail-point .bp-mono { font-size: 12px; color: #8a4a3c; line-height: 1.7; }
  .scan { font-family: "SF Mono", "Menlo", "Consolas", monospace; background: #f4f5f7; border: 1px dashed #d8dce2; border-radius: 10px; padding: 12px 14px; font-size: 11.5px; line-height: 2.0; color: #4a5260; }
  .scan .ln-tag { color: #9aa3b0; }
  .scan .hit { color: #c0392b; font-weight: 600; }
  .scan .ok { color: #1e8e5f; font-weight: 600; }
  .top-fix { background: #edf7f1; border-radius: 10px; padding: 12px 14px; margin-top: 18px; border: 1px solid #c8e6d4; }
  .top-fix .label { font-size: 12px; color: #1e8e5f; font-weight: 700; margin-bottom: 4px; }
  .top-fix .text { font-size: 12px; color: #333; line-height: 1.7; }
  .footer { text-align: center; padding: 16px 28px 18px; border-top: 1px solid #f0eeeb; background: #faf8f5; }
  .footer .brand { font-size: 12px; color: #888; }
  .footer .brand strong { color: #444; font-weight: 700; }
  .footer .follow { font-size: 11px; color: #bbb; margin-top: 3px; }

  /* ── 3:4 晒图卡（隐藏渲染，1080×1440 输出，编辑型引用卡版式） ── */
  #share-card {
    position: fixed; left: -9999px; top: 0;
    width: 540px; height: 720px;
    background: linear-gradient(170deg, #fffefa 0%, #faf5ec 100%);
    border: 1px solid #e8e4de;
    display: flex; flex-direction: column;
    padding: 40px 44px 0;
  }
  .sc-brand { font-size: 12px; font-weight: 700; color: #999; letter-spacing: 3px; }
  .sc-notebox { margin-top: 14px; background: #fffefa; border: 1px solid #e8e2d8; border-radius: 10px; padding: 11px 14px; text-align: left; }
  .sc-notebox .nb-label { font-size: 10px; color: #b5ada0; letter-spacing: 3px; font-weight: 600; }
  .sc-notebox .nb-title { font-size: 13.5px; font-weight: 700; color: #1a1a1a; margin-top: 5px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .sc-notebox .nb-excerpt { font-size: 11.5px; color: #a39a8d; line-height: 1.7; margin-top: 4px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
  .sc-quote-zone { flex: 1; display: flex; flex-direction: column; justify-content: center; position: relative; padding-top: 6px; }
  .sc-lead { font-size: 11.5px; color: #a39a8d; letter-spacing: 3px; }
  .sc-qmark { font-size: 52px; line-height: 1; color: {{GRADE_COLOR}}; font-weight: 800; font-family: Georgia, serif; margin-top: 10px; }
  .sc-qmark.close { text-align: right; margin-top: 6px; }
  .sc-quote { font-size: 25px; font-weight: 800; line-height: 1.78; color: #1a1a1a; text-align: left; letter-spacing: .5px; text-wrap: balance; padding: 0 6px; }
  .sc-attr { margin-top: 18px; text-align: right; font-size: 13px; font-weight: 700; color: #444; }
  .sc-attr span { display: block; font-size: 11px; color: #a39a8d; font-weight: 400; margin-top: 4px; }
  .sc-divider { height: 1px; background: #e8e2d8; margin-top: 6px; }
  .sc-bottom { display: flex; align-items: center; justify-content: space-between; padding: 20px 0 14px; }
  .sc-grade-name { font-size: 38px; font-weight: 800; letter-spacing: 3px; color: {{GRADE_COLOR}}; line-height: 1; }
  .sc-score { margin-top: 8px; font-size: 13px; font-weight: 700; color: #555; }
  .sc-score span { color: #b5ada0; font-weight: 400; }
  .sc-chips { display: flex; flex-direction: column; gap: 6px; align-items: flex-end; }
  .sc-chip-row { display: flex; gap: 6px; }
  .sc-chips .chip { font-size: 11px; font-weight: 700; padding: 4px 9px; border-radius: 12px; border: 1.5px solid; background: #fffefa; }
  .chip.pass { color: #1e8e5f; border-color: #1e8e5f55; }
  .chip.warn { color: #b8860b; border-color: #d4a84366; }
  .chip.fail { color: #c0392b; border-color: #c0392b55; }
  .sc-crown { font-size: 30px; margin-right: 8px; filter: drop-shadow(0 2px 4px rgba(168,127,47,.45)); }
  .sc-foot { border-top: 1px solid #eae4da; padding: 14px 0 18px; display: flex; align-items: center; gap: 10px; }
  .sc-foot img { width: 30px; height: 30px; border-radius: 50%; border: 1.5px solid #e8e4de; }
  .sc-foot .t1 { font-size: 12px; font-weight: 700; color: #444; }
  .sc-foot .t2 { font-size: 11px; color: #a39a8d; margin-top: 2px; }

  .btn-bar { position: fixed; right: 20px; bottom: 20px; display: flex; gap: 10px; }
  .btn-bar button { padding: 10px 16px; background: #1a1a1a; color: #fffefa; border: none; border-radius: 24px; font-size: 13px; font-weight: 600; cursor: pointer; opacity: 0.92; font-family: inherit; }
  .btn-bar button:hover { opacity: 1; }
  .btn-bar #btn-share { background: {{GRADE_COLOR}}; }
</style>
</head>
<body>
<div class="card" id="report-card">
  <div class="header">
    <img class="avatar" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFAAAABQCAIAAAABc2X6AAAQeUlEQVR42u1baVBUxxbue2dhBh0cxyAuhQOKYTGIcUM0oIhEjRrXRKWIJlGzWEZJYvaEJBXUSAlEgqUGNUZNiUu5UBKtSmkxRAVxKCwUUUBHgwuLICL73Hv7/fjqdd03ozLAaPKqOD+oC/Tt7q/P6dPfOacvIV3SJV3SJV3SJV3yTwn3LMbgOI7j5L9SSm3aUErt//h/BpjjOJ7n2bPNgxyq/YMkSf83gG1w8jwPlUqSJIqivRp5nlcoFHhFkiQ04DhOkiT2678UMIPHnltbW+Uz7tatm16v1+l0arWaUtra2lpXV1dbW9vU1MTaKJVKhUJhg1wUxX8XYKZVPEiSJAgCIUSr1Q4bNmz06NEvvviir69vnz599Hq9q6urUqkkhAiCUF9fX1NT8/fffxcWFprN5pycnOLiYvSJRaGUwkAeaR3/jPA8D7WoVCogIYSMHTt248aNV65coe2R5ubmzMzMmJgYo9GIflxcXNC5UqlkO+Wf1LBCoZAbMCFk9uzZH3zwwYQJE5h/Ki8vLy4uLikpuXnzZmVlZU1NDVpyHOfm5ta7d2+j0Th48OCAgABPT0+8cv/+/QMHDqSkpFy8eBGwYdXwBf+MqjmOw8KrVCrAHjt27KlTp5i6iouLN2zYEBkZ6e7u7kiHPXr0CA0NXbNmzeXLl9FDQ0PDpk2b+vbty1QNsXf1zwItLE2tVmM269evxzajlF69enXJkiXdu3eXuyIXmaj/K+wvKpWKNXZ1dY2Kirpw4QJ6u3Xr1sKFC9GJWq12onm3T7cKhcLFxYUQMnDgwLNnz1JKrVYrpTQ1NbVHjx5oBmxYmjYFeFxcXABGq9XGx8cze9m8eTOGe9aYmYvC8CEhIXfv3qWUNjU1UUq/+OILtGHOpgMCc8A2WbRokdVqbWlpoZSaTCYPDw9gxlZ66rbNLBlow8PDHz58CO9KKY2NjZX71U6KUqnUaDSEkDfffJMtaGFh4YABAzAK2jxdzPAZQDtmzJi6ujpKKZY/IyODrb3CeQLMW7duZctaVFTk4eHB8zwb62mhxQzUajXHcQMHDqyoqMC+lSTp4cOH3t7emIRTcLJVwxFgMBju3LkjSRIWNzs7W6vVqlQqnPxPZTNj62LnaDQas9lMKRUEAY5q48aNzMycLjCozz77DOsLuvrbb7/JzyrnGzZTLyEkOTmZ+WRJkqxWa2BgIMdxTlcvUzLHcf369cMOwoiU0mXLlslX2cnqZWjDw8OZJQuCQCnNz89Hg87vXqiLrS8TDJ2RkQGzQjhRV1fn5eXF83y7DJt3EDCiFrVaDetFTA+Kl52dLUmSUqmklAJ5h/2/IAiCILi7uyNmsEkhmEwmsEsMrdPpkpKSEDnbtO8UYJ7nKaUKhUIQhLfffjswMFAURTmqoqIi9ow9htmzULFN2wHUlpYWvV6/Z8+epUuXSpIkHwLco7CwEK/ABERRnDVrVkREhNVqZZTeObsXs3d1dbVYLCyOh3VRSufNmwdixPP8mDFjJk2aJMcj54827JKFVoQQd3f3VatWXbt2jVL6ySef2LhAEM+goCBEDvLR//rrL8YOnLCTwSLhJ6Ojo9kwECCfPHkyABNCjh8/Tik9efLk+++/7+fnJ4f0SOnfv//MmTNTU1NB19D/4wD7+PgwTymfQFhYGKOcbSpZ6eDuJYS88847j0y+4b8tLS19+/YdN24cpXTixIkTJ060Wq2lpaWXL1++du3anTt3GhsbWWzg4eHh5eU1ePDg559/3s3NDX8XRVEURbVaDSpuL9jh8kWUJInn+ffeey8rK+sJGcJ2AEYXVqvV398/JCSEbSE2nlKp7NevH55HjRql0+lYOkalUvn7+/v7+z+5f+SuoEnMtX///o9Mcdo7BdjwtGnTPDw8KisrHTFp/slQGcIZM2YolUpRFNmQ8MkI1jFSUFAQ/s5mjw0vPEZgmaA0LBNGCOnTp49NMpAlfeRRJNqIoujm5hYZGYlxbVLCHQEMi3355ZflbpClUaOjo9PT0zEzb29v/AvGiRmz09VeWEJTFEW8xfO8IAjr1q0jhDQ3NwuCgDYY183NDUeGHBI289SpU21yvR2nk4QQg8FQXV3NvAWbH+Ly8ePHDxo0iBBy5MgRmxyV1WoVBIF5dSZM83BCcqmuriaEhIaGmkwmbGZ4dULIggUL8Ja8PTq/du2aRqPBhJ/MQPg2MRNCfH19DQYDlhZ+QpKk6OjovXv3Tp06NTMzc+DAgUz/ycnJCxcuPHnyJMu5Qi32WU4oX5Kk9PT0adOm/fDDD5TS7t27Dxo06NKlS15eXiaTSafTsWNWr9fbg8GgRqPR29tbkqQ2TbqNExhLu3jxYhwYWM7m5uY5c+YQQiZPnkwp3b17NwzhwIEDlNLAwEC8Pm7cuLVr1544caKkpESuW/wsLi42mUzr1q0bNWoU2vv6+kJ7Bw8exE6+ffu22Wx2dXXlOE6j0ahUqpUrV2Ia9gfyzJkz2eHUWcDff/89i3ubmpqmTZtGCImMjLRarWazGUSXELJ9+3ZKaUlJybJly2yOlv379zMGLoriK6+8Iv9v9+7do6Ojr1y5wgKDlJQUOIWamprs7Oxu3bqxo/7LL7+0oQN45eOPP2and2cpxy+//IJ+GxsbMdfp06dTSisqKoxGI8dxr7/+OgvTIaWlpT/99NPMmTOxHWx4/4wZM1xcXHx8fGbMmJGQkGCTvgaAuLg4Qoi/v39dXV1RUVHv3r0JIRqNRq/XV1VVsUIMa5+YmMgCxo5YNQBDe2lpaeh31qxZhJCoqKj6+vozZ85EREQQQlj2ODEx0WbtmV08MueOyPaRgn8tX74cqZULFy4UFBT4+PjArZw/f14+EADv2LGjU4BZGpFtzs2bN+NABnlkLZctW5aenk4Igde5f//+li1b7t27xwAfOnSovr5eTgkbGxv37dv34MEDNuNt27ZVVlbKa2579uyBViELFy6srq7GEr/66qvw/+gQgNPS0thZ3ZEcCFw8AB86dIhS6uPjo9Ppbt++DQ0cP358+/btOJ/BjT766CNK6YkTJwghU6ZMycvLy8/PR2jBTBpqOXXqFCEkIiIiJycnPz9/8eLFhJBff/0VCyRJUllZmUajMRqN+/fvP3XqVHx8/L59+zDua6+9Rgj55ptvmJIBeN++fUzDHQEsN+mjR4/evXsXJyFKCiNGjFi6dOnJkycppW+88QZe+fDDD1EumD9/vryriIiImpoaKAQKrK+vnz17trxNWFjYvXv3JEmCMW/ZsoUQMnjw4JiYmN9//x3KB7ympqYhQ4ao1err16/jHAbgnTt3Os1ppaWlHT9+nOO4nTt3SpJUWloKFkkIiY+PP336NPbMkiVLMANRFHfs2DFv3rw5c+akpKQ0NDTYsA7Mftu2bXPnzp01a1ZycnJjYyODZLFY3N3dOY5DFpoQ4unp2dzczJYD1hsXFwf1AnBCQgLTcGcBJyUlbdiwgRCSl5fH5l1VVTV8+HCdTrdr1y6MMW/ePGZgNnLx4sWrV6/KY2l7YWdScnIyIWTTpk2iKFZXV2dmZp45cwYNIDU1NVqtdvTo0fK3HDyWHLL1K1euFBQUcByHuhal9Ntvv7VYLO++++7Dhw/j4+NRDa6srIS3YywFriU3N3f48OExMTHyeIC1YWyRudabN2/yPD9s2LDw8PALFy6MHz9+7Nix8rxSz549Q0JC8vPzKyoq2FulpaWOcOnHAsabCBLMZrPZbO7Vq5fBYMDAKSkpy5cvr6ioIIRcunRp/vz5AwYMsFgsgiBgBiCVyEXs3btXEIRFixZJktTQ0GBTxLAvIBiNRkmS0tLSsrKyDh8+LIpiS0uLPJwkhEyaNMlqtebm5rJbAiUlJZ29HIPZILmjUChGjhwp53E6nc7f31+j0Rw9erSmpqZnz54ajebWrVuM0LPG8J9ardbT09PV1ZWd6vZWDc5469YtZAUUCkVISIicY7A+z549y9wktr1Wq2W5tE5lZ5mvnjNnDiMSjBuCZiMtznFcRkYGS9/KXVRqampYWFhQUFBkZOT58+flp6g9ZkrpH3/84eXlpVartVrt9evX5ZsfbzU0NOj1+sDAQNBVrCmIdMcB25RFV69ezQo8K1eu1Ol0CxYsqK6ubmpqGjp0KF5Zvny5Pdlqr+D1GzduoJL+448/2jA2gJ8yZQrP80iG4SSHx+p4tGRTK8SZBFMURREMhFK6YsUKZLyGDh1qMBgePHjAohkW/bz00ktxcXEZGRkmk+nYsWOxsbHBwcE4xu1XB0Ow471v375lZWXyXYBFT01NJYR8/vnnlZWVYD5OqK3JNbx7926c+4ww3bhxIyoqihAyYsQIQRAQ4sTGxjIyjGZgufY9Hzt2zB4wXkRXkZGRP//8MyEkICAgOztbjrm1tXXFihVQ5gsvvKBWq+X3vTqb9EB1Z9y4cfJTNDExUa/Xg0iVl5eLolhbW2s0GhUKxblz59jUoWqLxbJr166vv/569erV33333cGDB8vLy+XsGs945eDBgzzPDxgwAFHU6tWrob2EhAQs0JEjR0aOHIk8IfwL8/ZOqCSyW0OEkODg4KSkpMzMzJycnF69emEk5KIRHpw7d65Hjx6enp4I+ltbW218rD3lYvsWv+7evRuxPuBB5s6di8m89dZbw4cPZzk9eUnVaSU15qttKBur0CMqRAyUkZGBvKyPj09ubi7bk/YCY4FLx3Nra+tXX30lHzckJGTr1q1VVVXDhg1D0kOevrQvxDmtUCwvT+PGjfwKz5kzZxoaGtavX+/r6yvPhKnV6vj4eJBkhk2OWa7hP//8Mzg4GLT50KFDa9asQZ4MfzEYDNhcGP1xlUdnFoftS6FYUZ1Ot379ej8/P7RE6tDPzy8uLg60LCAgICkpyWKxPNKqy8vL9+7dixiTEDJ//nxQF0rp4cOHwXnk7vMJdVYH1cs5ruRHUjae561WK85AkD6r1RoQEFBYWFhQUBASEsIqLCNHjhw6dKiXl5fBYKitrS0rKyssLMzLy8PN0tDQ0E8//XT69Omo2vA8HxYWlpOTo1arWUH0ySco+LzzbyvZC+5a2BS+kKMGHwgKCgoNDX2kBvz8/FatWpWVlcUYBc7YtWvXyt1Sm+p1nGxw7TLsNktVWBpBEIYMGWI2m2tra8PDwxcsWBAbG3v79u2ysrLy8vKWlhaFQuHu7m40GpEDZEU5SZJUKlV6evrs2bMRdbU5HKtdPMVLWm0KnBnLZiNr8zgiCV7NyEx6erpGo0EtxsGLEs/iYpqDmKOjo+GlQSogzEsDJDuikLUAW3qcK36KnrnNiMJBzIGBgenp6W0GDCaTCVcH2nU5pgNxAtcxzA6eAQqFAlejx4wZM3fu3AkTJnh7e7u5uaHyWldXZ7FYTp8+ffjwYVxYgU92JILv8IcgXIf17Og1IZ7HWYVfn3vuuZ49ewLw/fv3q6qq2LHH87zjvqfDXorrjG2zAq8jsIHH5rSEAbfXzXbmUrxzPgFo1zLJ7xC0a97s255O+SCncJJncyffKR9wOfkznsdlPztwa0yeuHXit2pO/lDL8QK84wvh3M9YnsqneJ26d/C/t1X+1Z/iOQW5vADwVGZFnonIYbM7LvIjDQ//lo/tuqRLuqRLuqRLuuSpyH8ACQIRRhGsFiEAAAAASUVORK5CYII=" alt="破壁者" />
    <h1>读者视角 · 笔记解读报告</h1>
    <div class="note-title">《{{NOTE_TITLE}}》</div>
  </div>
  <div class="persona">
    <div class="p-label">本 次 读 者</div>
    <div class="p-name">{{PERSONA_EMOJI}} {{PERSONA_NAME}}</div>
    <div class="p-tags">{{PERSONA_TAGS}}</div>
  </div>
  <div class="score-section">
    <div class="score-ring {{RING_CLASS}}">
      <svg width="110" height="110" viewBox="0 0 110 110">
        <circle class="track" cx="55" cy="55" r="48"/>
        <circle class="fill" cx="55" cy="55" r="48" stroke-dasharray="{{DASH_FILL}} {{DASH_TOTAL}}"/>
      </svg>
      {{RING_CROWN}}
      <div class="score-num">{{TOTAL_SCORE}}<span>/100</span></div>
    </div>
    <div class="grade-badge">{{GRADE_LABEL}}</div>
    <div class="grade-sub">{{GRADE_SUB}}</div>
    {{MODE_LINE}}
    {{DOWNGRADE_BLOCK}}
    {{RECHECK_BLOCK}}
  </div>
  <div class="body">
    <div class="section-head">
      <div class="tick" style="background:#2472b0;"></div>
      <div class="name">读者视角</div>
      <div class="pts">{{READER_SCORE}}<span>/60</span></div>
    </div>
    <div class="journey">
      <div class="step">
        <div class="node {{Q1_STATUS}}">{{Q1_ICON}}</div>
        <div class="row"><span class="q">停不停？</span><span class="metric">点击率检查</span><span class="s">{{Q1_SCORE}}<span>/{{Q1_MAX}}</span></span></div>
        <div class="bar-bg"><div class="bar-fill {{Q1_STATUS}}" style="width:{{Q1_PCT}}%;"></div></div>
        <div class="verdict">{{Q1_VERDICT}}</div>
      </div>
      <div class="step">
        <div class="node {{Q2_STATUS}}">{{Q2_ICON}}</div>
        <div class="row"><span class="q">读不读？</span><span class="metric">完读率检查</span><span class="s">{{Q2_SCORE}}<span>/{{Q2_MAX}}</span></span></div>
        <div class="bar-bg"><div class="bar-fill {{Q2_STATUS}}" style="width:{{Q2_PCT}}%;"></div></div>
        <div class="verdict">{{Q2_VERDICT}}</div>
      </div>
      <div class="step">
        <div class="node {{Q3_STATUS}}">{{Q3_ICON}}</div>
        <div class="row"><span class="q">赞不赞？</span><span class="metric">互动率检查</span><span class="s">{{Q3_SCORE}}<span>/{{Q3_MAX}}</span></span></div>
        <div class="bar-bg"><div class="bar-fill {{Q3_STATUS}}" style="width:{{Q3_PCT}}%;"></div></div>
        <div class="verdict">{{Q3_VERDICT}}</div>
      </div>
      <div class="step">
        <div class="node {{Q4_STATUS}}">{{Q4_ICON}}</div>
        <div class="row"><span class="q">粉不粉？</span><span class="metric">转粉率检查</span><span class="s">{{Q4_SCORE}}<span>/{{Q4_MAX}}</span></span></div>
        <div class="bar-bg"><div class="bar-fill {{Q4_STATUS}}" style="width:{{Q4_PCT}}%;"></div></div>
        <div class="verdict">{{Q4_VERDICT}}</div>
      </div>
      {{JOURNEY_END}}
    </div>
    {{HEART_BLOCK}}
    {{BAIL_BLOCK}}
    <div class="section-head" style="margin-top:26px;">
      <div class="tick" style="background:#5a6b85;"></div>
      <div class="name">平台视角</div>
      <div class="pts">{{PLATFORM_SCORE}}<span>/40</span></div>
    </div>
    <div class="scan">
{{SCAN_LINES}}
    </div>
    <div class="top-fix">
      <div class="label">{{FIX_LABEL}}</div>
      <div class="text">{{TOP_FIX}}</div>
    </div>
  </div>
  <div class="footer">
    <div class="brand">👀 <strong>读者视角Skill</strong> · 破壁者AI进化论出品</div>
    <div class="follow">发笔记前，先听听读者怎么说</div>
  </div>
</div>

<div id="share-card">
  <div class="sc-brand">👀 读者视角 Skill</div>
  <div class="sc-notebox">
    <div class="nb-label">被 解 读 的 笔 记</div>
    <div class="nb-title">《{{NOTE_TITLE}}》</div>
    <div class="nb-excerpt">{{NOTE_EXCERPT}}……</div>
  </div>
  <div class="sc-quote-zone">
    <div class="sc-lead">读 完 这 篇 之 后 ， T A 说 ——</div>
    <div class="sc-qmark">“</div>
    <div class="sc-quote">{{SHARE_QUOTE}}</div>
    <div class="sc-qmark close">”</div>
    <div class="sc-attr">—— {{PERSONA_EMOJI}} {{PERSONA_NAME}}<span>{{PERSONA_TAGS_INLINE}}</span></div>
  </div>
  <div class="sc-divider"></div>
  <div class="sc-bottom">
    <div>
      <div class="sc-grade-name">{{SC_CROWN}}{{GRADE_LABEL}}</div>
      <div class="sc-score">综合 {{TOTAL_SCORE}}<span>/100</span></div>
    </div>
    <div class="sc-chips">
      <div class="sc-chip-row">
        <div class="chip {{Q1_STATUS}}">停 {{Q1_ICON}}</div>
        <div class="chip {{Q2_STATUS}}">读 {{Q2_ICON}}</div>
        <div class="chip {{Q3_STATUS}}">赞 {{Q3_ICON}}</div>
      </div>
      <div class="sc-chip-row">
        <div class="chip {{Q4_STATUS}}">粉 {{Q4_ICON}}</div>
        <div class="chip {{Q5_STATUS}}">审 {{Q5_ICON}}</div>
        <div class="chip {{Q6_STATUS}}">推 {{Q6_ICON}}</div>
      </div>
    </div>
  </div>
  <div class="sc-foot">
    <img src="data:image/png;base64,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" alt="读者视角" />
    <div>
      <div class="t1">读者视角Skill</div>
      <div class="t2">发笔记前，先听听读者怎么说</div>
    </div>
  </div>
</div>

<div class="btn-bar">
  <button id="btn-share" onclick="saveImg('share-card','读者视角-晒图卡.png')">⬇️ 晒图卡 3:4</button>
  <button onclick="saveImg('report-card','读者视角-完整报告.png')">⬇️ 完整报告</button>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script>
function saveImg(id, filename) {
  if (typeof html2canvas === "undefined") {
    alert("当前处于离线环境，图片组件未能加载，请直接截图保存。");
    return;
  }
  var el = document.getElementById(id);
  var restore = null;
  if (id === "share-card") { restore = el.style.left; el.style.left = "0px"; el.style.zIndex = "-1"; }
  html2canvas(el, { scale: 2, backgroundColor: "#f0eeeb", useCORS: true }).then(function (canvas) {
    var a = document.createElement("a");
    a.download = filename;
    a.href = canvas.toDataURL("image/png");
    a.click();
    if (restore !== null) { el.style.left = restore; el.style.zIndex = ""; }
  }).catch(function () {
    if (restore !== null) { el.style.left = restore; el.style.zIndex = ""; }
    alert("生成图片失败，请直接截图保存。");
  });
}
</script>
</body>
</html>
```

## 手动替换模式（仅环境不支持执行代码时使用）

1. 逐字复制上方 ```html 代码块全部内容，不得修改样式。头像已内嵌
2. 替换所有 `{{占位符}}`。`{{GRADE_COLOR}}` `{{GRADE_BG}}` 多处出现，全部替换；`{{GRADE_COLOR}}20` 的后缀是透明度，保留
3. 状态规则（全6问）：百分比 ≥72 → pass/✓，48-71 → warn/!，<48 → fail/✗
4. **评分永远百分制**：纯文本模式下，停不停按原始满分11、过不过审按原始满分21打分后等比折算回 15/25（round(原始÷原始满分×名义满分)）。总分=六问折算分相加；READER=Q1-4之和（/60），PLATFORM=Q5-6之和（/40）。纯文本模式填 `{{MODE_LINE}}`：`<div class="mode-line">📎 本次未含首图 · 评分按可检测内容折算 · 补传可解锁完整解读</div>`，完整模式为空
5. `{{JOURNEY_END}}`：无划走点 → `<div class="journey-end done"><div class="node pass">✦</div>旅程完成</div>`；有划走点 → `<div class="journey-end broken"><div class="node fail">⊘</div>旅程在这里中断 · 见划走点</div>`
6. `{{HEART_BLOCK}}`（心动点，结构同划走点，类名 heart-point/hp-label/hp-quote/hp-mono，标签「✨ 心动点 · 位置」）；`{{BAIL_BLOCK}}` 同前版
7. `{{FIX_LABEL}}`：一刷即爆 →「🚀 离满分差的那口气」，其余 →「💊 最值得改的一处」
8. 一刷即爆且无压级时：`{{RING_CLASS}}`=`crowned`、`{{RING_CROWN}}`=`<div class="crown">👑</div>`、`{{SC_CROWN}}`=`<span class="sc-crown">👑</span>`；其余等级三者均为空。`{{NOTE_EXCERPT}}` 填正文开篇约30-40字。`{{SHARE_QUOTE}}` 中的换行写为 `<br>`（2-3行等长的设计断行）。`{{DOWNGRADE_BLOCK}}` `{{RECHECK_BLOCK}}` 同前版规则
9. `{{DASH_TOTAL}}` 固定 `301.6`；`{{DASH_FILL}}` 查下表
10. 全文搜索 `{{` 确认零残留后保存为 `checkup-report.html`

### DASH_FILL 对照表（总分 → 数值）

```
0→0.0　1→3.0　2→6.0　3→9.0　4→12.1　5→15.1　6→18.1　7→21.1　8→24.1　9→27.1
10→30.2　11→33.2　12→36.2　13→39.2　14→42.2　15→45.2　16→48.3　17→51.3　18→54.3　19→57.3
20→60.3　21→63.3　22→66.4　23→69.4　24→72.4　25→75.4　26→78.4　27→81.4　28→84.4　29→87.5
30→90.5　31→93.5　32→96.5　33→99.5　34→102.5　35→105.6　36→108.6　37→111.6　38→114.6　39→117.6
40→120.6　41→123.7　42→126.7　43→129.7　44→132.7　45→135.7　46→138.7　47→141.8　48→144.8　49→147.8
50→150.8　51→153.8　52→156.8　53→159.8　54→162.9　55→165.9　56→168.9　57→171.9　58→174.9　59→177.9
60→181.0　61→184.0　62→187.0　63→190.0　64→193.0　65→196.0　66→199.1　67→202.1　68→205.1　69→208.1
70→211.1　71→214.1　72→217.2　73→220.2　74→223.2　75→226.2　76→229.2　77→232.2　78→235.2　79→238.3
80→241.3　81→244.3　82→247.3　83→250.3　84→253.3　85→256.4　86→259.4　87→262.4　88→265.4　89→268.4
90→271.4　91→274.5　92→277.5　93→280.5　94→283.5　95→286.5　96→289.5　97→292.6　98→295.6　99→298.6
100→301.6
```
