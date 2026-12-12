# Pop or Flop

Find out why some of your posts pop and others flop.

**Live:** https://quadirturner.github.io/pop-or-flop/

![Pop or Flop](og.png)

Drop an analytics export from YouTube Studio, Meta Business Suite (Instagram and Facebook), TikTok Studio, X or LinkedIn. Pop or Flop scores every post against its own usual and shows what your hits have in common.

- **Pops and flops.** Each post is compared with the median of the ten posts published around it, so a growing account isn't judged against its own past. A pop scores 2x or more, a flop half or less.
- **Patterns.** Weekday, time of day, video length, format, title length, title features, words and the gap since the previous post.
- **What to do next.** A ranked list of findings, each checked with a Mann-Whitney U test and labelled as a strong signal or worth testing.
- **Private.** Everything runs in the browser. Files are never uploaded.

Reads CSV, TSV and Excel files, detects columns automatically (including localized headers and day-first dates), and lets you fix any guess under Columns.

## How it's built

One HTML file with no build step. It loads Google Fonts, and SheetJS from cdnjs only when an Excel file is opened.
