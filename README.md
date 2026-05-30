# Erika-Seeger-Stiftung für Tumorkranke

Website der Erika-Seeger-Stiftung für Tumorkranke im Klinikum am Steinenberg Reutlingen.

Gehostet via **GitHub Pages** unter:  
`https://[ihr-username].github.io/erika-seeger-stiftung/`

---

## Struktur

```
erika-seeger-stiftung/
├── index.html        # Haupt-Website (alle Seiten, Navigation, Inhalte)
├── README.md         # Diese Datei
└── .nojekyll         # Verhindert Jekyll-Verarbeitung durch GitHub Pages
```

---

## Fotos einfügen

Alle Bildplatzhalter sind bereits vorbereitet. So fügen Sie ein Foto ein:

**1. Foto hochladen**  
Erstellen Sie einen Ordner `images/` und laden Sie Ihre Fotos dort hoch:
```
images/
├── hero.jpg
├── erika-seeger.jpg
├── palliativstation.jpg
└── wandern.jpg
```

**2. Platzhalter ersetzen**  
In `index.html` suchen Sie nach `hr-img-ph` (Hero-Bild) oder `photo-slot` (Seitenbilder) und ersetzen Sie den Platzhalter durch ein `<img>`-Tag:

```html
<!-- Vorher -->
<div class="hr-img">
  <div class="hr-img-ph">...</div>
</div>

<!-- Nachher -->
<div class="hr-img">
  <img src="images/hero.jpg" alt="Klinikum am Steinenberg Reutlingen">
</div>
```

---

## Änderungen vornehmen

Alle Inhalte befinden sich in der einzigen Datei `index.html`.  
Suchen Sie einfach nach dem gewünschten Text und bearbeiten Sie ihn direkt.

Wichtige Stellen:
- **IBAN/BIC** → Suche nach `DE22 6405`
- **Telefon** → Suche nach `93939-0`
- **Kontaktadresse** → Suche nach `Friedrich-Ebert-Straße`
- **Spendenformular-Link** → Suche nach `Spendenformular (.pdf)` und tragen Sie die URL ein
- **Impressum/Datenschutz** → Suche nach `href="#"` im Footer

---

## GitHub Pages aktivieren

1. Repository auf GitHub erstellen: `erika-seeger-stiftung`
2. Dateien hochladen (oder per Git pushen)
3. Repository → **Settings** → **Pages**
4. Source: `Deploy from a branch` → Branch: `main` → Folder: `/ (root)`
5. Speichern — nach ca. 1–2 Minuten ist die Seite live

---

## Eigene Domain einrichten (optional)

Falls Sie eine eigene Domain verwenden möchten (z.B. `www.erika-seeger-stiftung.de`):

1. Bei Ihrem Domain-Anbieter einen CNAME-Eintrag setzen:  
   `www` → `[ihr-username].github.io`
2. In GitHub Pages unter **Custom domain** Ihre Domain eintragen
3. **Enforce HTTPS** aktivieren

---

## Kontakt / Pflege

Bei technischen Fragen zur Website wenden Sie sich an Ihren Webentwickler.  
Inhaltliche Änderungen können direkt in `index.html` vorgenommen werden.
