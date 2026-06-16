# Etienne Schnaudt – 3D Portfolio

Portfolio-Website mit einer interaktiven Three.js-Hero-Szene (schwebende Würfel),
dunklem Theme und Neon-Akzenten. Gebaut mit Next.js 16 (App Router) und Tailwind v4.

## Stack

- Next.js 16 (App Router, Turbopack)
- Three.js (pures WebGL, ohne react-three)
- Tailwind CSS v4
- TypeScript
- Inter via `next/font` (wird beim Build selbst gehostet)

## Lokal starten

```bash
npm install
npm run dev
```

Läuft dann auf http://localhost:3000

## Build testen

```bash
npm run build
npm start
```

## Auf Vercel deployen

Variante 1 – über GitHub (empfohlen):

```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/DEIN-USER/etienne-3d-portfolio.git
git push -u origin main
```

Danach auf vercel.com → "Add New… → Project" → das Repo auswählen → Deploy.
Next.js wird automatisch erkannt, du musst nichts konfigurieren.

Variante 2 – per CLI, direkt aus diesem Ordner:

```bash
npm i -g vercel
vercel
```

## Inhalte anpassen

- Name & SEO-Metadaten: `app/layout.tsx`
- Hero-Text & Buttons: `app/components/HeroOverlay.tsx`
- Über mich: `app/components/About3D.tsx`
- Projekte (Array oben in der Datei): `app/components/Projects3D.tsx`
- Kontakt, E-Mail & Social-Links: `app/components/Contact3D.tsx`

## Design anpassen

Die Neon-Farben und Animationen liegen in `tailwind.config.ts`
(`theme.extend.colors.neon` bzw. `keyframes`/`animation`). Tailwind v4 lädt diese
Config über die Zeile `@config "../tailwind.config.ts";` in `app/globals.css` –
die Zeile also nicht entfernen.

Die 3D-Szene selbst (Anzahl Würfel, Farben, Licht) steckt in
`app/components/Hero3D.tsx`.

## Noch offen / TODO

- E-Mail, LinkedIn- und GitHub-Links in `Contact3D.tsx` sind Platzhalter – prüfen.
- Impressum/Datenschutz im Footer verlinken (in DE Pflicht, sobald die Seite live ist).
