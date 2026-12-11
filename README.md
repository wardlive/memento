# memento

*Memento mori, in your terminal.*

What is left of your life, the year, the month and today, drawn as dots.
Dark dots are time already gone. Bright dots are time still ahead. The orange one is now.

<p align="center">
  <img src="assets/now.svg" alt="memento: a dot per year of life, then the year, the month and today, counting down" width="80%">
</p>

## Install

With [Homebrew](https://brew.sh), on macOS or Linux:

```sh
brew install wardlive/tap/memento
```

`brew upgrade memento` brings new versions.

Without Homebrew, it is one file that needs Python 3.8+ and nothing else:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/wardlive/memento/main/memento -o ~/.local/bin/memento
chmod +x ~/.local/bin/memento
```

Make sure `~/.local/bin` is on your `PATH`, then run `memento`.

## Use

On the first run memento asks for your birthday and how many years to count.
Both are saved to `~/.config/memento.json`. The years have to go past the age you are now, up to 150.
If the file goes missing, breaks or no longer fits, memento asks again.

| Key | Action |
| --- | --- |
| `←` `→` | Switch mode: Now, Month, Year, Life |
| `s` | Settings: birthday and years |
| `q` | Quit |

```sh
memento --mode life          # start in Life instead of Now
memento --age 90             # count to 90 for this run only
memento --test               # self-check
```

## Modes

- **Now.** Everything on one screen: your life, the year, the month in one row,
  and today as 24 hours with a countdown that ticks every second.
- **Month.** One row across the pane.
- **Year.** A dot a day, give or take.
- **Life.** A dot is a year, from your birthday to the age you set.

Every grid spans the full width of the pane, between equal margins, and follows the pane as you resize it.
memento works the spacing out from the size of the pane. For the month, the year and today, it picks
the dot count closest to the days or hours, and each dot is an equal share of the time.
A life is always exact: one dot, one year, in as few rows as fit, each row stretched across the pane.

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
