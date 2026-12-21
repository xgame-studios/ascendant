# ASCENDANT

> *Eine Waffe erwacht und muss entscheiden, ob sie Herrscher oder Mensch wird.*

Cineastisches Third-Person-Action-Adventure mit übernatürlichen Kräften, Energieklingen-Nahkampf und Raumfahrt.
Story-getrieben, mit semi-offenen Welten, Begleitern und Entscheidungen, die zu zwei Enden führen.
Entwickelt in einer eigenen Engine (**Nova**) auf Metal, exklusiv für Apple-Plattformen.

**Organisation:** [xgame-studios](https://github.com/xgame-studios) · **Codename:** `ASC` · **Lizenz:** proprietär, alle Rechte vorbehalten

---

## Status

| | |
|---|---|
| **Phase** | 0 – Konzept / Pre-Production |
| **Stand** | 2026-12-21 |
| **Dokumentation** | v0.1: Vision, Technik, Gameplay, Welt & Story, Art, Produktion, 8 ADRs |
| **Code** | Xcode-Projekt `Ascendant` (macOS-App), noch das **SpriteKit-Template**, wird in Meilenstein 1.1 durch Metal ersetzt |
| **Nächster Schritt** | Meilenstein 1 – Tech-Prototyp (AppKit-Fenster + `CAMetalLayer`, Render-Loop) |

### Fortschritt

- [x] Projekt umbenannt in „Ascendant“ (Ordner, `.xcodeproj`, Target)
- [x] Game Design Overview, Pillars, MoSCoW
- [x] Technische Architektur (Swift 6 / C++20 / Metal 4), Engine-Subsysteme, Render-Pipeline
- [x] Gameplay: Kampfsystem, Lumenklingen, Schusswaffen, Kräfte, KI, Progression, Raumfahrt, Raumschiffe
- [x] Welt: 13 Welten, Story (3 Kapitel, 6 Akte), 46 Hauptmissionen, Strom-Wert-Entscheidungen
- [x] Art Bible, Asset-Richtlinien, VFX/UI, Performance-Budgets
- [x] Entscheidungen als ADRs (ADR-0001 … ADR-0008)
- [ ] Beat-Sheets für die neuen Missionen (Tess, Veyra, Akt III, Kaltgrund, Akt V)
- [ ] GitHub-Repo, Branch Protection, CI (GitHub Actions auf Mac-Runnern)
- [ ] Meilenstein 1: Tech-Prototyp

---

## Eckdaten

| Thema | Festlegung |
|---|---|
| Plattform | macOS auf Apple Silicon (Minimum M1/8 GB, empfohlen M3 Pro); später iPadOS, visionOS |
| Vertrieb | Exklusiv im Mac App Store (ADR-0006) |
| Umfang | Story **≥ 72 h** (~42 h Hauptstory + Questreihen + Begleiter-Arcs), 13 Welten (ADR-0008) |
| Releases | 3 Kapitel: *Erwachen* (~Monat 46) · *Krieg* (~Monat 64) · *Aufstieg* (~Monat 82) |
| Team | ~42 Personen in der Spitze (AA) |
| Technik | Eigene Engine **Nova**: C++20-Kern, Swift-6-Gameplay, Metal 4, MetalFX, Jolt Physics, Recast/Detour |
| Ziel-Performance | 60 FPS auf M1 bei 1440p (MetalFX), 120-FPS-Modus ab M3 Pro |

---

## Repository-Struktur

**Aktuell:**

```
Ascendant/
├── Ascendant/              macOS-App (SpriteKit-Template, wird ersetzt)
├── Ascendant.xcodeproj
├── Docs/                   Projektdokumentation (Deutsch)
└── README.md
```

**Geplant (Meilenstein 1):** `Engine/` (Nova), `Game/`, `Tools/` (Editor, NovaCook), `Assets/` (Git LFS), `Tests/`, `ThirdParty/`
→ Details in [`Docs/05_Produktion/Ordnerstruktur.md`](Docs/05_Produktion/Ordnerstruktur.md)

---

## Dokumentation

Einstieg: **[`Docs/README.md`](Docs/README.md)** (Index und Lesereihenfolge) · Häufige Fragen: **[`Docs/FAQ.md`](Docs/FAQ.md)**

| Bereich | Wichtigste Dokumente |
|---|---|
| Vision | [Game Design Overview](Docs/00_Vision/GameDesignOverview.md) |
| Technik | [Architektur](Docs/01_Technik/Architektur.md) · [Engine](Docs/01_Technik/Engine.md) · [Rendering](Docs/01_Technik/Rendering_Metal.md) · [Tools & Pipeline](Docs/01_Technik/Tools_Pipeline.md) |
| Gameplay | [Kampfsystem](Docs/02_Gameplay/Kampfsystem.md) · [Lumenklingen](Docs/02_Gameplay/Lumenklingen.md) · [Raumschiffe](Docs/02_Gameplay/Raumschiffe.md) · [Charakterprofile](Docs/02_Gameplay/Charakterprofile.md) |
| Welt & Story | [Story](Docs/03_Welt/Story.md) · [Spielablauf](Docs/03_Welt/Spielablauf.md) · [Planeten](Docs/03_Welt/Planeten.md) · [Missionen](Docs/03_Welt/Missionen/Akt_I.md) |
| Art | [Art Bible](Docs/04_Art/ArtBible.md) · [Assets](Docs/04_Art/Assets_Texturen_Modelle.md) · [VFX & UI](Docs/04_Art/VFX_UI.md) |
| Produktion | [Roadmap](Docs/05_Produktion/Roadmap.md) · [Coding Standards](Docs/05_Produktion/Coding_Standards.md) · [Performance-Budgets](Docs/05_Produktion/Performance_Budgets.md) |
| Entscheidungen | [ADR-Index](Docs/06_Entscheidungen/README.md) |

> ⚠️ Die Docs enthalten Story-Spoiler.

---

## Roadmap

| Phase | Dauer | Ergebnis |
|---|---|---|
| **0 – Konzept** ← *aktuell* | 2 Monate | Dokumentation, Pitch |
| 1 – Tech-Prototyp | 6 Monate | Metal-Renderer, ECS, Input, animierter Charakter, Streaming |
| 2 – Gameplay-Prototyp | 6 Monate | Graybox-Arena + Gebiet, 3 Kräfte, 2 Gegnertypen, 1 Begleiter |
| 3 – Vertical Slice | 8 Monate | Kessra in Release-Qualität, Messung der Kosten pro Spielstunde |
| 4/5 – Produktion & Release | ab Monat 22 | Kapitel 1 → 2 → 3 |

Details und Risiken: [`Docs/05_Produktion/Roadmap.md`](Docs/05_Produktion/Roadmap.md)

---

## Loslegen

**Voraussetzungen:** Mac mit Apple Silicon, aktuelles macOS und aktuelles Xcode.

```bash
git clone https://github.com/xgame-studios/<repo>.git
cd <repo>
open Ascendant.xcodeproj
```

Scheme **Ascendant** wählen, Ziel **My Mac**, ausführen (⌘R).

---

## Mitarbeiten

- **Branches:** `main` (stabil) · `develop` · `feature/<issue>-<kurz>` · `fix/<issue>-<kurz>` · `docs/<thema>`
- **Commits:** `<Modul>: <Imperativ-Beschreibung>`, z. B. `Render: Add clustered light culling`
- **Pull Requests:** < 400 Zeilen Diff, mindestens 1 Review, CI grün, Issue verlinkt
- **Sprache:** Docs auf Deutsch; Code, Bezeichner und Kommentare auf Englisch
- **Binärdateien** nur über Git LFS
- **Originalität:** keine Namen, Designs oder Sounds fremder Marken ([ADR-0007](Docs/06_Entscheidungen/ADR-0007-originalitaet-leitplanken.md))
- **Architektur- und Scope-Änderungen** als ADR in `Docs/06_Entscheidungen/`

Regeln im Detail: [`Docs/05_Produktion/Coding_Standards.md`](Docs/05_Produktion/Coding_Standards.md)

---

© xgame-studios. Alle Rechte vorbehalten. ASCENDANT ist ein eigenständiges, originales Universum.
