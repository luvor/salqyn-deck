# SALQYN — Pitch Deck

Первый AI-managed smart-vending в Центральной Азии.
**Холодное. Рядом. Без касс. AI ведёт операционку — вы получаете процент.**

Питч-дек для акселератора **Astana Innovations**.

## Смотреть онлайн

→ **https://luvor.github.io/salqyn-deck/**

## Что внутри

- `docs/` — собранный статический сайт (GitHub Pages раздаёт отсюда).
- `slidev-deck/` — исходник на [Slidev](https://sli.dev): `slides.md` + `style.css`.

## Локальная разработка

```bash
cd slidev-deck
npm install
npm run dev        # http://localhost:3030
```

## Пересборка для GitHub Pages

```bash
cd slidev-deck
npm run build:pages   # slidev build --base /salqyn-deck/ --out ../docs
```

После сборки закоммить `docs/` и запушь — Pages обновится автоматически.

## TODO основателя

В деке есть видимые `TODO`-бейджи и HTML-комментарии `<!-- TODO(основатель): ... -->`
для данных, которые нельзя выдумывать: имена и бэкграунд команды, статус ТОО,
LOI/подписанные точки, цифры рынка (TAM), CapEx/COGS/payback, сумма SAFE-раунда,
контакты. Заполни их перед показом инвесторам.

> Project Vend (Anthropic + Andon Labs) и бенчмарк Vending-Bench-2 упоминаются как
> отраслевой референс жизнеспособности AI-вендинга — **не партнёрство и не endorsement**.
