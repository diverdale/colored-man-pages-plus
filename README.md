# colored-man-pages-plus

A semantic, themeable man-page colorizer for zsh — a drop-in upgrade to
oh-my-zsh's `colored-man-pages`.

The stock plugin can only tint by *text attribute*: `less`'s termcap exposes
just bold, underline, and standout, so every bold token gets one color and
every underlined token another. **colored-man-pages-plus** colors by *meaning*
instead — section headers, commands, flags, arguments, paths, and literals each
get their own role color — which is what makes curated themes worthwhile.

```
SYNOPSIS
   grep [OPTION...] PATTERNS [FILE...]
   -i, --ignore-case   ignore case
   grep -r 'foo' /var/log
   ^^^^  ^^        ^^^^^^^^
   cmd   flag      path        (each a distinct, theme-defined color)
```

## Features

- **Semantic highlighting** — headers, sub-headers, commands, flags, arguments,
  paths, literals, and synopsis punctuation, derived from groff/mandoc's own
  formatting plus light heuristics (so bold/italic come from groff, not guesses).
- **Curated themes** — Dracula, Catppuccin Mocha, Gruvbox, Tokyo Night, a
  `light` variant, and `ansi` (inherits your terminal's 16 colors).
- **`auto` mode** — detects your terminal background (OSC 11) and picks the
  `light` theme on light backgrounds, your configured dark theme otherwise.
- **Truecolor with graceful fallback** — 24-bit → 256 → 16 colors automatically.
- **Clickable cross-references** — `name(1)` refs and URLs become OSC-8
  hyperlinks in terminals that support them.
- **Section separators** — subtle rules between top-level sections.
- **`man-theme` command** — list, live-preview, and switch themes on the fly.
- **Fail-safe** — respects `NO_COLOR`, never colorizes piped/redirected output,
  and passes any unrecognized text through untouched.

## Install (oh-my-zsh)

```sh
git clone https://github.com/<you>/colored-man-pages-plus \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/colored-man-pages-plus"
```

Then add it to your plugin list in `~/.zshrc` (and remove the stock
`colored-man-pages` to avoid both wrapping `man`):

```sh
plugins=(... colored-man-pages-plus)
```

## Usage

Just use `man`. To explore themes:

```sh
man-theme                      # list themes (active marked)
man-theme preview gruvbox      # render a sample page in a theme
man-theme set tokyonight       # switch for this session
man-theme set dracula --save   # ...and persist to ~/.zshrc
```

## Configuration

All optional. Defaults: `dracula` theme, links on, separators on.

```sh
# Pick a theme (either form works)
zstyle ':colored-man:theme' name catppuccin
export COLORED_MAN_THEME=catppuccin

# Dark theme chosen by `auto` mode (default: dracula)
export COLORED_MAN_THEME=auto
export COLORED_MAN_DARK_THEME=gruvbox

# Override individual roles (hex or ANSI index)
typeset -A COLORED_MAN_OVERRIDE
COLORED_MAN_OVERRIDE[flag]="#ff5555"

# Toggle features
export COLORED_MAN_SEPARATORS=off
export COLORED_MAN_LINKS=off

# Use our pager even if you already set MANPAGER
export COLORED_MAN_FORCE=1
```

### Roles

| Role | Matches |
|------|---------|
| `header` / `subheader` | `NAME`, `SYNOPSIS`, sub-sections |
| `command` | the page's command and `name(N)` cross-refs |
| `flag` | `-i`, `--ignore-case` |
| `argument` | italic placeholders like `PATTERNS`, `file` |
| `path` | `/var/log`, `~/.config` |
| `literal` | `'quoted'` / `"quoted"` strings |
| `punct` | brackets and pipes in `SYNOPSIS`; separator rules |
| `default` | body text (usually left as the terminal default) |

## How it works

`man` formats a page and pipes it to `$MANPAGER`. The plugin points `MANPAGER`
at `lib/shim.sh`, which runs the text through `lib/colorize.awk` (in byte mode
for deterministic parsing) and into `less -R`. The awk engine decodes
groff/mandoc backspace overstrike into bold/underline attributes, assigns
semantic roles, and emits ANSI escapes the resolver built for your color depth.

## Themes

Themes live in `themes/*.zsh` as plain role→color maps. Copy one to add your
own; drop it in the `themes/` directory and it shows up in `man-theme list`.

## Tests

```sh
zsh test/run.zsh
```

Plain zsh + `diff`, no external test dependencies. Covers the overstrike
decoder, semantic roles, UTF-8 safety, OSC-8 links, separators, the color
resolver (incl. 256/16 downgrades), `NO_COLOR` passthrough, and theme/override
resolution, against captured `man` fixtures.

## Compatibility

Works with groff and mandoc man implementations (Linux, macOS, BSD). Requires
zsh and `awk`; `less` is used when available. Truecolor is detected via
`$COLORTERM`; otherwise it degrades to 256- or 16-color automatically.
