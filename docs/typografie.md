# Schriftgrössen und Abstände

Entwurf eines einheitlichen Systems für Schriftgrössen, Zeilenhöhen und Abstände. Alle Werte stehen als CSS-Variablen in `assets/styles/frontend/scss/_custom-properties.scss`; angewendet werden sie in `base/_type.scss` und `base/_layout.scss`.

## Grundsätze

1. **Die Grundschrift bleibt ruhig.** 16 px auf dem Smartphone, 17 px auf dem Desktop. Sie gilt für die ganze Seite und wird vererbt.
2. **Die Titel wachsen mit dem Bildschirm, der Text kaum.** Auf kleinen Screens liegen die Stufen näher beisammen (Faktor rund 1.2), auf grossen weiter auseinander (rund 1.25).
3. **Je grösser die Schrift, desto enger die Zeilen.** Fliesstext 1.65, Titel 1.2 bis 1.4.
4. **Ein Titel gehört zum Text, der ihm folgt.** Davor steht viel Raum, danach wenig.
5. **Abstände stammen aus einem Raster** von 4 und 8 Pixeln.

Alle fluiden Werte skalieren linear zwischen 360 px und 1440 px Viewport-Breite (`clamp-calc()`).

## Schriftgrössen

| Stufe | Variable | Mobile | Desktop | Zeilenhöhe |
| --- | --- | --- | --- | --- |
| Hero | `--sacp-font-size-display` | 32 px | 56 px | 1.15 |
| h1 | `--sacp-font-size-h1` | 28 px | 40 px | 1.2 |
| h2 | `--sacp-font-size-h2` | 24 px | 32 px | 1.25 |
| h3 | `--sacp-font-size-h3` | 20 px | 24 px | 1.3 |
| h4 | `--sacp-font-size-h4` | 18 px | 20 px | 1.35 |
| h5 | `--sacp-font-size-h5` | 16 px | 18 px | 1.4 |
| h6 | `--sacp-font-size-h6` | 16 px | 17 px | 1.4 |
| Lead | `--sacp-font-size-lead` | 18 px | 20 px | 1.5 |
| Text | `--sacp-font-size-base` | 16 px | 17 px | 1.65 (Fliesstext), 1.5 (sonst) |
| Klein | `--sacp-font-size-sm` | 14 px | 15 px | für Bereiche mit durchgehend kleiner Schrift |
| Sehr klein | `--sacp-font-size-xs` | 12 px | 13 px | |

## Abstände

| Variable | Wert | Verwendung |
| --- | --- | --- |
| `--sacp-space-1` … `--sacp-space-8` | 4, 8, 12, 16, 24, 32, 48, 64 px | Raster für alle Abstände |
| `--sacp-flow` | 12 → 16 px | zwischen Absätzen, Listen, Inhaltselementen |
| `--sacp-section-padding-y` | 32 → 56 px | Innenabstand der Artikel oben und unten |
| `--sacp-section-padding-x` | 16 → 72 px | Innenabstand der Artikel links und rechts |

Abstände der Titel (Mobile → Desktop):

| Stufe | davor | danach |
| --- | --- | --- |
| h1 | 32 → 48 px | 16 → 24 px |
| h2 | 32 → 48 px | 8 → 12 px |
| h3 | 24 → 32 px | 8 px |
| h4 | 24 px | 8 px |
| h5 | 24 px | 4 px |
| h6 | 16 px | 4 px |

Folgt ein Titel direkt auf einen Titel, beträgt der Abstand 8 px.

## Was sich gegenüber vorher ändert

- Die Titel wurden bisher über Bootstrap/RFS skaliert. Auf dem Smartphone lagen h1 bis h5 zwischen 27 und 20 px, also kaum unterscheidbar und gross im Verhältnis zu 16 px Text.
- Titel hatten oben und unten denselben Abstand und standen damit gleich weit vom vorherigen wie vom folgenden Text entfernt.
- Die Grundgrösse wurde auf jedem `div` neu gesetzt. Das ist entfernt; sie steht jetzt auf `body` und wird vererbt. Ein Container kann eine andere Grösse setzen, und alles darin folgt ihm. `small` bleibt relativ (87.5 % der Umgebung).
- Der Fliesstext wuchs von 16 auf 18 px, neu von 16 auf 17 px.
- Absätze haben nur noch einen Abstand nach unten.
- Blocksatz aus dem Editor wird unterhalb von 768 px linksbündig dargestellt.
- Lange Wörter in Titeln werden auf kleinen Screens getrennt.

## Noch nicht umgestellt

Einzelne Komponenten haben weiterhin eigene feste Grössen, die nicht aus den Variablen stammen: die Desktop-Navigation, die Kopfzeile, die Service-Links mit den grossen Zahlen, das Hero-Element (Knopf) sowie Icons in Hinweisboxen. Sie fallen nicht aus dem Rahmen, sind aber noch nicht auf die Skala abgebildet.

## Mobile Navigation

| Ebene | Mobile | Tablet |
| --- | --- | --- |
| 1 | 18 px, halbfett | 20 px |
| 2 | 16 px | 17 px |
| 3 | 15 px | 16 px |
| 4 | 14 px | 15 px |

Die Zeilen sind mindestens 44 px hoch, damit sie mit dem Finger gut zu treffen sind.
