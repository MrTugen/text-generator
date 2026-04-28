# Text Generator

Vue 3-applikasjon som setter sammen bokstavbilder (PNG) til ett ferdig bilde.

## Kom i gang

```bash
npm install
npm run dev
```

Åpne [http://localhost:5173](http://localhost:5173) i nettleseren.

## Legg til en ny font

1. Lag en mappe under `public/fonts/<FontNavn>/`
2. Legg inn `A.png`, `B.png`, … `Z.png` (og valgfritt `0.png`–`9.png`)
3. Legg til fonten i `public/fonts/fonts.json`:
   ```json
   [
     { "label": "Navn som vises", "folder": "FontNavn" }
   ]
   ```
4. Last inn siden på nytt — ingen rebuild nødvendig

## Spacing

- **18 px** mellom hver bokstav
- **72 px** for mellomrom

## Bygg for produksjon

```bash
npm run build
```

Output havner i `dist/`.
