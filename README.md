<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png">
  <img src="images/hero.png" alt="GSans">
</picture>

# GSans

Google Sans Flex с полной кириллицей. Кириллица меняется по всем пяти осям вместе с латиницей.

**[Скачать TTF](https://github.com/yzewe/gsans/raw/main/fonts/GSans.ttf)** · [WOFF2](https://github.com/yzewe/gsans/raw/main/fonts/GSans.woff2)

| Ось | Тег | Диапазон | По умолчанию |
|---|---|---|---|
| Толщина | `wght` | 1–1000 | 400 |
| Ширина | `wdth` | 25–151 | 100 |
| Скругление | `ROND` | 0–100 | 0 |
| Наклон | `slnt` | −10–0 | 0 |
| Оптический размер | `opsz` | 1–144 | 18 |

- Весь диапазон U+0400–052F, знаки ₽ ₴ № ₸ ₮
- Болгарские, сербские, башкирские и чувашские формы включаются по языку текста
- Кернинг и ударения над любой буквой

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/glyphs-dark.png">
  <img src="images/glyphs.png" alt="Все буквы">
</picture>

## GSans Mono

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/mono-dark.png">
  <img src="images/mono.png" alt="GSans Mono">
</picture>

Моноширинный, для кода, адресов и таблиц. Оси: `wght` 300–800, `ROND` 0–100, `slnt` −10–0.

**[Скачать TTF](https://github.com/yzewe/gsans/raw/main/fonts/GSansMono.ttf)** · [WOFF2](https://github.com/yzewe/gsans/raw/main/fonts/GSansMono.woff2)

## GSans Code

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/code-dark.png">
  <img src="images/code.png" alt="GSans Code">
</picture>

Google Sans Code с кириллицей и настоящим курсивом. Оси: `wght` 300–800, `MONO` 0–1. Прямые формы букв в курсиве включает `ss02`.

**[Скачать TTF](https://github.com/yzewe/gsans/raw/main/fonts/GSansCode.ttf)** · [курсив](https://github.com/yzewe/gsans/raw/main/fonts/GSansCode-Italic.ttf) · [WOFF2](https://github.com/yzewe/gsans/raw/main/fonts/GSansCode.woff2) · [курсив WOFF2](https://github.com/yzewe/gsans/raw/main/fonts/GSansCode-Italic.woff2)

## Для сайта

```css
@font-face {
  font-family: "GSans";
  src: url("GSans.woff2") format("woff2");
  font-weight: 1 1000;
  font-stretch: 25% 151%;
  font-style: oblique 0deg 10deg;
}

h1 {
  font: 850 56px "GSans";
  font-stretch: 146%;
  font-variation-settings: "ROND" 100;
}
```

## Лицензия

[SIL Open Font License 1.1](OFL.txt). Кириллица © 2026 [yzewe](https://github.com/yzewe).

Основа — [Google Sans Flex](https://github.com/googlefonts/googlesans-flex) © 2015 The Google Sans Flex Authors. Основа GSans Code — [Google Sans Code](https://github.com/googlefonts/googlesans-code) © 2025 The Google Sans Code Project Authors. Проект не связан с Google LLC. Google Sans — товарный знак Google LLC.
