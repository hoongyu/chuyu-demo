**English** | [简体中文](README.zh-CN.md)

# Chuyu · product demo prototype

Chuyu (初语) is a layered Chinese reading support system for preschool children. This repository holds an interactive demo of its six screens. The interface itself is in Chinese.

Live: <https://hoongyu.github.io/chuyu-demo/> (GitHub Pages, deployed automatically on every push to `main`)

## What it shows

The six screens follow one real week, so their order is the workflow:

| | Screen | What to look at |
|---|---|---|
| 1 | Teacher | Confirm three summaries with one click each; a structured record grows on the right in real time |
| 2 | Child | A desktop training robot: spoken questions plus physical part cards, no continuous screen time |
| 3 | Kindergarten | Class dashboard and export of process records |
| 4 | Child profile | Ten-week curves, a responsiveness judgment, and a switch that turns automatic generation off for comparison |
| 5 | Suggested practices | Not ranked, not highlighted, not preselected; each option sits next to its level of evidence and its limits |
| 6 | Parents | A weekly notice with instant search over the full text |

Use the left and right arrow keys to move between screens, or jump straight to one with `#1` to `#6` in the address bar.

**All data is simulated; no real children are involved.** The kindergarten and child names on screen are fictional.

## Engineering constraints

- One self-contained HTML file, about 61 KB, with **no external requests, no CDN, no web fonts and no browser storage**
- Behaves the same opened by double click (`file://`) or served over `http://`, and works offline
- Fits both phones and desktops

## Layout

```
web/index.html            the whole site
.github/workflows/        publishes main to Pages
```

The source is maintained in a separate working directory. `web/index.html` in this repository is overwritten by a sync script, so do not edit it here.

## License

The code is licensed under the [Apache License 2.0](LICENSE).
