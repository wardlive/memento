# memento

*Memento mori, in your terminal.*

What is left of the month, the year and your life, drawn as dots.
Dark dots are time already gone. Bright dots are time still ahead. The orange one is now.

<p align="center">
  <img src="assets/year.svg" alt="memento in Year mode: 21 days left" width="49%">
  <img src="assets/life.svg" alt="memento in Life mode: about 43 years left" width="49%">
</p>

## Install

One file, Python 3.8+ and nothing else. macOS and Linux.

```sh
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/wardlive/memento/main/memento -o ~/.local/bin/memento
chmod +x ~/.local/bin/memento
```

Make sure `~/.local/bin` is on your `PATH`, then run `memento`.

## Use

On the first run memento asks for your birthday and how many years to count.
Both are saved to `~/.config/memento.json`.

| Key | Action |
| --- | --- |
| `Tab` `←` `→` `1` `2` `3` or a click | Switch between Month, Year and Life |
| `s` | Settings: birthday and years |
| `q` | Quit |

```sh
memento --mode life          # start in Life mode
memento --age 90             # count to 90 for this run only
memento --test               # self-check
```

## Modes

- **Month.** One dot per day.
- **Year.** Dots fill the width of the pane in whole rows, so the grid is always a clean rectangle.
  Each dot is an equal share of the year, close to one day.
- **Life.** The same, from your birthday to the age you set.

The grid follows the size of the pane and redraws as soon as you resize it.

## Keep it open in Rex

memento reports how to start it again with the
[Program Resume Protocol](https://www.superlogical.com/rex/docs/build/program-resume) (OSC 7577).
In [Rex](https://www.superlogical.com/rex/), trust it once in `~/.config/rex/init.lua`
and it comes back after a restart:

```lua
rex.set("resume.trust.memento", { command = { "memento" } })
```

## License

[MIT](LICENSE)
