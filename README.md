# World Cup Score Widget for OBS

Free, public, browser-source scoreboard widget for World Cup streams.

Live demo:

```text
https://ashlom.github.io/worldcup-score-widget/
```

![World Cup Score Widget preview](assets/preview.png)

Repository:

```text
https://github.com/ashlom/worldcup-score-widget
```

## Features

- Works as an OBS Browser Source.
- Transparent background for overlays.
- Auto-selects live, next, or latest match.
- Refreshes match data every 30 seconds by default.
- Compact stream-corner layout by default.
- Team names, scores, flags, live status, and scorers.
- Manual mode for fallback or custom matches.
- Static HTML/CSS/JS, no build step.

## OBS Setup

1. Add a new `Browser` source in OBS.
2. Use this URL:

```text
https://ashlom.github.io/worldcup-score-widget/
```

3. Recommended size for a stream corner:

```text
430 x 120
```

4. Optional OBS settings:

- Enable `Refresh browser when scene becomes active`.
- Use `Refresh cache of current page` if the source gets stuck.

## URL Options

Show the current live match, or the next match if none is live:

```text
https://ashlom.github.io/worldcup-score-widget/?mode=live
```

Show a specific match:

```text
https://ashlom.github.io/worldcup-score-widget/?match=79
```

Show a team match:

```text
https://ashlom.github.io/worldcup-score-widget/?team=Argentina
```

Change refresh interval, minimum 15 seconds:

```text
https://ashlom.github.io/worldcup-score-widget/?interval=15
```

Hide scorers:

```text
https://ashlom.github.io/worldcup-score-widget/?scorers=0
```

Use the wider original layout:

```text
https://ashlom.github.io/worldcup-score-widget/?full=1
```

Manual mode:

```text
https://ashlom.github.io/worldcup-score-widget/?home=Argentina&away=Brasil&hs=1&as=0&status=LIVE&stage=Final
```

Manual mode with scorers:

```text
https://ashlom.github.io/worldcup-score-widget/?home=Argentina&away=Brasil&hs=2&as=1&status=LIVE&homeScorers=Messi%2022'&awayScorers=Vinicius%2051'
```

## Auto Mode

Without parameters, the widget picks the match in this order:

1. Live match.
2. Next scheduled match.
3. Latest finished match.

## Data Source

This widget reads match data from:

```text
https://worldcup26.ir/get/games
```

API project:

```text
https://github.com/rezarahiminia/worldcup2026
```

The API is public and allows browser requests with CORS.

## Local Use

You can also download this repo and open `index.html` directly in OBS:

1. Add a new `Browser` source.
2. Enable `Local file`.
3. Select `index.html`.

## License

MIT
