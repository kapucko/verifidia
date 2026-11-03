# Web Verifidia

Statický web na [Jekylli](https://jekyllrb.com/), ktorý GitHub Pages zostaví automaticky pri každom pushnutí (rovnako ako `mid`). Slovenčina je na `/`, angličtina na `/en/`.

## Kde čo upraviť

| Čo chcem zmeniť | Súbor |
|---|---|
| Slovenské texty, nadpisy, tlačidlá, menu | `_data/sk.yml` |
| Anglické texty (rovnaká štruktúra) | `_data/en.yml` |
| E-mail, telefón, LinkedIn, firemné údaje v pätičke | `_data/kontakt.yml` |
| Ľudia v sekcii „Kto stojí za Verifidiou“ (meno, rola, popis, LinkedIn, fotka) | `_data/ludia.yml` |
| Farby, písma a vzhľad sekcií | `assets/css/dizajn.css` (blok `:root` hore) |
| Rozloženie a medzery | `assets/css/zaklad.css` |
| Logo (monogram V) a ikona Nodiem | `_includes/monogram.html`, `_includes/nodiem-ikona.html`, `assets/img/favicon.svg` |
| Poradie sekcií / skrytie sekcie | `index.html` a `en/index.html` |
| Rozloženie konkrétnej sekcie | `_includes/sekcie/*.html` |

Prázdna hodnota v `kontakt.yml` (`""`) sa na webe nezobrazí. **E-mail `info@verifidia.sk` je zatiaľ len zástupný, treba ho overiť.**

### Pravidlá pre `.yml` súbory

- Meňte len text za dvojbodkou, názov pred ňou nechajte.
- Ak text obsahuje dvojbodku `:`, dajte ho celý do úvodzoviek `"..."`.
- Odsadenie musí byť medzerami, nie tabulátorom.
- Keď pridáte text do `sk.yml`, pridajte ho aj do `en.yml` pod rovnaký názov.

## Zverejnenie na GitHub Pages

1. Vytvorte repozitár (napr. `kapucko/verifidia`) a nahrajte doň obsah tohto priečinka.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, vetva `main`, priečinok `/ (root)`.
3. Web bude na `https://kapucko.github.io/verifidia/`. Pri takejto adrese nastavte v `_config.yml` `baseurl: "/verifidia"`, inak sa nenačítajú štýly.

### Vlastná doména (napr. verifidia.sk)

1. **Settings → Pages → Custom domain**, GitHub vytvorí súbor `CNAME`.
2. U registrátora nastavte DNS podľa [návodu GitHubu](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
3. V `_config.yml` nastavte `url: "https://www.verifidia.sk"` a `baseurl: ""`.
4. Zapnite **Enforce HTTPS**.

## Lokálny náhľad (nepovinné)

```bash
bundle install
bundle exec jekyll serve
```

Web bude na `http://localhost:4000`, anglická verzia na `http://localhost:4000/en/`.

## Štruktúra

```
_config.yml              nastavenia (adresa webu)
_data/sk.yml, en.yml     všetky texty v dvoch jazykoch
_data/kontakt.yml        kontaktné údaje
_data/ludia.yml          ľudia za Verifidiou
_layouts/default.html    kostra stránky
_includes/               hlavička, pätička, logo, graf závislostí
_includes/sekcie/        sekcie úvodnej stránky
assets/css/              zaklad.css (rozloženie) + dizajn.css (vzhľad)
index.html               SK úvodná stránka
en/index.html            EN úvodná stránka
404.html                 neexistujúca stránka
```
