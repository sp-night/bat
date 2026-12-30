<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/sharkdp/bat">Bat</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.tmTheme`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Bat themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.tmTheme`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Bat themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.tmTheme`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Bat themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

bat reads themes from the `themes` folder of its config directory, and only
after they have been compiled into its cache.

Grab the flavour you want (or all three), then build the cache:

```sh
mkdir -p "$(bat --config-dir)/themes"
curl -Lo "$(bat --config-dir)/themes/sp_night_noite.tmTheme" \
  https://raw.githubusercontent.com/sp-night/bat/main/themes/sp_night_noite.tmTheme
bat cache --build
```

Then name it in your shell rc:

```sh
export BAT_THEME="sp_night_noite"
```

delta shares bat's cache, so the same theme works there, in `~/.gitconfig`:

```ini
[delta]
    syntax-theme = sp_night_noite
```

> [!NOTE]
> On Debian and Ubuntu the command may be called `batcat`.

## What gets themed

| `.tmTheme` scope | Role | Meaning |
|---|---|---|
| `keyword` / `storage` | `syntax.keyword` | the expressway, in *marginal* |
| `entity.name.function` / `keyword.operator` | `syntax.function` / `syntax.operator` | what the code does is *sereno*, the cold signage of dawn |
| `entity.name.type` / `entity.name.namespace` | `syntax.type` / `syntax.namespace` | what the code is, in *temporal* |
| `constant.numeric` / `constant.language` | `syntax.number` / `syntax.constant` | literal values burn in *sódio* |
| `string` / `constant.character.escape` | `syntax.string` / `syntax.escape` | strings are *ibira*, and the escapes inside them stand out |
| `comment` / `punctuation` | `syntax.comment` / `syntax.punctuation` | legible, and one step behind the code |
| `markup.inserted` / `markup.changed` / `markup.deleted` | `git.added` / `git.modified` / `git.removed` | the only three colours a diff gets |
| `gutterForeground` / `lineHighlight` | `ui.fg_muted` / `ui.selection` | line numbers recede, and `--highlight-line` is *vidro* |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`bat.tmTheme.tmpl`](bat.tmTheme.tmpl) is the full record of which `.tmTheme` scope means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding what a keyword looks like.

## License

[MIT](LICENSE)
