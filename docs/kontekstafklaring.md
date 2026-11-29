# Kontekstafklaring v1 — Hoppferd

Dette dokument er afklaringsoutputtet fra kontekstafklaringssyntetisatoren. Det er det
fundament, som strukturstrategisyntetisatoren og programmelbyggesyntetisatoren skal
operere på. Hardware-begrænsningerne nedenfor er ikke uforudsete fejl — de er
strukturelle parametre, der er indlejret i alle efterfølgende beslutninger.

## 1. Produktkontekst

- Arbejdstitel: **Hoppferd** — familievenligt 2D-platformspil.
- Eneste mål-enhed: **Jolla Phone 2026**. Ingen server, intet netværk, intet krav om
  internet. Al progression og highscore er lokal på enheden.
- "Familievenligt": ikke-voldeligt indhold, få og tydelige regler, korte sessioner
  (2–5 min), ingen reklamer, ingen køb i app, ingen konto.
- Licens: GPLv3 (se `LICENSE`). Alle anvendte komponenter skal være GPLv3-kompatible.

## 2. Hardware-virkelighed (strukturelle parametre)

Målplatformens konstaterede virkelighed:

- Arkitektur: `linux-aarch64` (Sailfish OS / Mer-baseret, ARM64).
- Windowing: **Wayland** (Lipstick-compositor), Mali-GPU til stede.
- Konstaterede symptomer ved forsøg på OpenGL-initialisering:
  - `SdlError: Could not bind EGL API`
  - `SIGSEGV (0xb)` — near-null-dereferens efter fejlet EGL-init (typisk null display /
    funktionspeger, der kaldes uden check).

### Bindende konsekvenser (beslutninger, ikke forslag)

1. **Ingen EGL/OpenGL-kodevej er et krav.** Rendering skal gå gennem et CPU-baseret
   framebuffer (RGBA32), præsenteret via Wayland `wl_shm` shared memory. SDL2 må kun
   anvendes som window/input-abstraktion med software-rendereren
   (`SDL_RENDERER_SOFTWARE`) — aldrig som EGL/GL backend.
2. **Adskillelse af pixels og præsentation.** Spil/render skriver til et virtuelt
   framebuffer; et separat præsentationsmodul ejer `wl_shm`/SDL-software-vejen.
   Backend skal kunne udskiftes uden at røre spillogik (f.eks. hvis en fungerende
   Mali/EGL-driver senere bevises på enheden).
3. **Ingen antagelser om GPU, shaders, VBO eller EGL overhovedet.** Mali-GPU'en
   ignoreres indtil videre; den er ikke en forudsætning for noget.
4. **Ingen hard crash ved init-fejl.** Ved enhver init-fejl skal appen lukke kontrolleret
   med en tydelig fejlbesked — SIGSEGV-mønsteret må ikke kunne opstå.
5. **Tidlig on-device smoke test.** En "hello pixels"-test (én frame via wl_shm/SDL
   software, præsenteret på skærmen) skal køre på den faktiske enhed, før der skrives
   gameplay-kode.
6. **Input er touch, og orienteringen er låst til portræt (vertikal).** Multi-touch via
   SDL2 events (Wayland-input); ingen tastatur eller mus antages. Portræt er en fast
   strukturel parameter, ikke en antagelse: spillet designes kun til vertikal skærm,
   landskab/horisontal understøttes ikke i v1. Skærmopløsning er stadig ukendt på
   forhånd: håndter dynamisk resize inden for portræt.
7. **Ydelsesramme for software rendering på mobil aarch64-CPU:** intern opløsning
   540p–720p med integer-skalering til fuld skærm; mål 60 fps stabilt; RAM-budget
   under 100 MB.

## 3. Teknologikontekst

- Sprog: **C++17** (Sailfish/RPM-venligt, lav overhead på aarch64). C er et acceptabelt
  alternativ.
- Build: **CMake**, mål `aarch64-linux-gnu` (Sailfish SDK eller native build på
  enheden). Packaging som **RPM** til Sailfish OS.
- Afhængigheder: **SDL2** alene (Wayland video, software renderer, touch events).
  Undgå alle SDL/EGL/GL-kodeveje. Ingen asset-biblioteker før der er et konkret behov.
- Kodesprog: engelsk. UI-sprog: dansk (åbent spørgsmål, se §7).

## 4. Spilkoncept-kontekst

- Kerne: løb og hop gennem 2D-baner, saml objekter (stjerner/mønter), undgå simple
  forhindringer, nå målet. **Dobbelt-hop** er signaturmekanikken (titlen: "Hoppferd").
- Baner: få, hånddesignede, korte — designet til 2–5 minutters sessioner. Banerne
  scroller **vertikalt** (nedefra og op); kameraet følger spilleren opad. Den vertikale
  retning er en konsekvens af portræt-parameteren og passer til hop-mekanikken.
- Styring: virtuelle touch-knapper (venstre/højre + hop) placeret til portræt-format,
  justerbar placering, betjenbar med tommelfingre.
- Progress: lokal highscore og bane-progression på enheden.

## 5. Udviklingskontekst

- Repository udgangspunkt: kun `LICENSE` (GPLv3). Intet eksisterende kode.
- Primær testmiljø er den fysiske enhed; smoke test først, derefter gameplay.
- Ingen CI antages i v1.

## 6. Succeskriterier (acceptance)

1. Appen starter på Jolla Phone 2026 uden EGL-fejl og uden crash.
2. Stabil 60 fps software-renderet gameplay med touch-styring.
3. Installerbar RPM; mindst én komplet bane kan gennemføres fra start til mål.

## 7. Åbne spørgsmål til projektkonceptualisatoren

(Blokerer ikke strukturstrategien, men bør afklares senest ved bygningen af v1.)

- Faktisk skærmopløsning på Jolla Phone 2026 (højde × bredde i portræt)?
- Lyd og musik nødvendig i v1?
- UI-sprog: dansk, engelsk eller begge?
- Kun single-player, eller lokal 2-spiller på samme skærm?
- Asset-stil: pixelart eller simple geometriske/vektorformer?

## 8. Ikke-mål for v1

Online multiplayer, konti, reklamer, køb i app, 3D-grafik, GPU-baserede effekter,
tunge partikel-/skyggesystemer, eksternt achievements-backend, netværkskommunikation
af nogen art.
