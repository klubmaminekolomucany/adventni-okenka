# Adventní okénka Olomučany 2026

Otevři index.html v prohlížeči. Není potřeba instalovat žádné závislosti.

## GitHub Pages
Nahraj index.html, style.css a složku images do kořene veřejného repozitáře. V Settings → Pages vyber Deploy from a branch, main, / (root), Save.

## Video 24. prosince
V index.html najdi sekci id="prekvapeni". Nahraď její obsah například následujícím HTML (VIDEO_ID nahraď skutečným ID videa na Vimeo):

```html
<h2 id="surprise-title">Naše vánoční písnička</h2>
<iframe class="video" src="https://player.vimeo.com/video/VIDEO_ID" title="Vánoční písnička" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>
```

U YouTube použij https://www.youtube-nocookie.com/embed/VIDEO_ID. Autor musí povolit vložení videa na web. Změnu ulož a commitni až v okamžiku zveřejnění. Pokud vložení není povoleno, použij obyčejný odkaz na video.

Font Montserrat se použije, pokud je dostupný na zařízení; jinak systémový font. Web nepotřebuje externí fonty ani JavaScript.
