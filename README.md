# Cinematic Color Palettes

[हिन्दी](README.hi.md)

Ready-to-use colour palettes for dark fantasy posters and video grades, with hex
codes, usage ratios and text-colour guidance. Built around a red-sun signature
style: deep reds, warm ivory type, soft gold accents.

## Palettes

- [Red Sun](palettes/red-sun.md) - signature dark fantasy
- [Ashen Kingdom](palettes/ashen-kingdom.md) - desaturated ruin and fog
- [Golden Door](palettes/golden-door.md) - divine light against darkness
- [Monk Dawn](palettes/monk-dawn.md) - orange robe, snow, red sky
- [Neon Noir](palettes/neon-noir.md) - neon-lit streets and deep urban shadows
- [Emerald Forest](palettes/emerald-forest.md) - deep greens, mist and gold light

## Usage ratio

60 percent dominant dark, 30 percent supporting tone, 10 percent accent.
Text is almost always ivory (#F5EFE0) or soft gold (#D9B36A) on these palettes -
never pure red text on red art, never black text on dark art.

Machine-readable data: [palettes.json](palettes.json).
Companion to [cinematic-poster-video-editing](https://github.com/Akhilappu1527/cinematic-poster-video-editing).

## Use in CSS

Save [palettes.css](palettes.css) next to your HTML and load it with:

```html
<link rel="stylesheet" href="palettes.css">
```

Each custom property is named `--<palette>-<number>`, starting at 1 in the
same order as that palette in `palettes.json`. For example, use the fourth
Red Sun colour as a background and the fifth for text:

```css
.red-sun-card {
  background-color: var(--red-sun-4);
  color: var(--red-sun-5);
}
```

## Verify your export

Install the checker dependency and run the quality gates:

```bash
pip install -r requirements.txt
poster-check export.mp4 --loudness --motion
```

Details: [docs/using-poster-check.md](docs/using-poster-check.md).

## Licence

MIT.
