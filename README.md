# memento

*Memento mori, in your terminal.*

What is left of the month, the year and your life, drawn as dots.
Dark dots are time already gone. Bright dots are time still ahead. The orange one is now.

<p align="center">
  <img src="assets/year.svg" alt="memento in Year mode: 21 days left" width="49%">
  <img src="assets/life.svg" alt="memento in Life mode, a dot per year: about 33 years left" width="49%">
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
| `Tab` | Next mode: Month, Year, Life. `Shift+Tab` goes back |
| `u` | In Life: what a dot stands for, `auto`, `years` or `quarters` |
| `s` | Settings: birthday and years |
| `q` | Quit |

```sh
memento --mode life          # start in Life mode
memento --age 90             # count to 90 for this run only
memento --test               # self-check
```

## Modes

- **Month.** A dot a day, spread across the pane.
- **Year.** A dot a day, give or take.
- **Life.** From your birthday to the age you set. `u` picks what a dot is:
  `auto` fills the pane, `years` puts a decade in each row, `quarters` gives a dot to every three months.
  The line at the top says what one dot is right now.

Every grid is a clean rectangle across the full width of the pane, with equal margins.
memento works the spacing out from the size of the pane, so that the number of dots comes as close
as it can to the days or years it stands for. When they can't match exactly, each dot is an equal
share of the time. Resize the pane and the grid follows.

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
