# La Pelu Alternativa · web de proposta

Web d'una pàgina en català (`/`) i castellà (`/es/`), feta el 28/11/2026 per ensenyar-la al negoci. Publicada amb GitHub Pages: https://webnovadigitalstudio-rgb.github.io/la-pelu-alternativa-web/

## Dades del negoci
Carrer del Comandant Benítez, 26, 08028. Tel. 93 681 62 12 (Google Maps). 4,8 a Google; Maps la marca com a espai amigable LGTBIQ+ i accessible.

## D'on surt cada cosa
- Serveis, marques, horari i 17 fotos: fitxa de Treatwell (ara no hi accepten reserves; els preus de Treatwell eren tots de 10 € i no es fan servir)
- Foto del mural: Google Maps
- Descripció de l'equip i del local, i valoració 5,0 (3 opinions verificades): Treatwell
- Transport (metro, bus i Bicing): parades d'OpenStreetMap; els minuts a peu són aproximats (80 m per minut)

No s'ha inventat res: ni preus, ni horaris, ni opinions. El que falta surt a la web com a espai pendent o amb un enllaç per trucar.

## Pendent de confirmar amb el client
- [ ] Confirmar telèfon i si tenen WhatsApp o Instagram per demanar hora
- [ ] Preus
- [ ] Marques amb què treballen (Treatwell deia JC Colors, Cabeza Negra, Nirvel, Olaplex, Wella, Schwarzkopf; a les fotos surt Crazy Color)
- [ ] Avís legal i privacitat
- [ ] Les opinions de Treatwell són de fa més de tres anys
- [ ] La guia del color fantasia és informació general

## Com editar-la
- El text és a `src/pagina.html`, amb les dues llengües juntes: `[[text en català||texto en castellano]]`.
- Després d'editar: `python build.py` genera `index.html` (català) i `es/index.html` (castellà).
- Commit + push a `main` i GitHub Pages la torna a publicar sola en un minut.
- `assets/base.css` i `assets/base.js` són la base comuna (menú, horari amb «obert ara», galeria, formularis).
- Té `noindex` fins que el client l'aprovi: treure `<meta name="robots" content="noindex">` de `src/pagina.html`.
