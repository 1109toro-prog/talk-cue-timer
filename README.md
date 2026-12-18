# Talk Cue Timer｜舉牌提詞機

A stage-side timer for conferences and seminars. It shows a big clock and a cue card that turns green / yellow / red at 10 min, 5 min and time-up, so the person holding up signs for speakers knows exactly when to do it.

研討會、論壇用的舉牌計時器：大時鐘加提示牌，剩 10 分、5 分、時間到會變綠、黃、紅，讓負責舉牌的人一眼就知道該舉哪張。

**Live demo:** https://1109toro-prog.github.io/talk-cue-timer/

![screenshot](screenshot.png)

## Features
- Paste the schedule (one talk per line, can be copied straight from Excel)
  `13:00-13:20 Speaker A｜Keynote` or `13:20 Speaker B 15` (minutes)
- Lines containing 「不舉牌」 are timed without cue cards (e.g. opening ceremony)
- Delays push later talks back automatically, with a projected finish time
- +1 / −1 min, restart, previous talk, sound cues, full screen
- Progress is saved in the browser, so a refresh does not lose it

## Background
Originally made for timekeeping at a university industry forum.

## Notes
Built with help from Claude (Anthropic). MIT License.
