# Kontekstafklaring — Hoppferd

Læs først `docs/vision.md`.

## Mål og rammer

- Mål-enhed: **Jolla Phone 2026** — linux-aarch64, Sailfish OS, Wayland, Mali-GPU.
- v1: offline single-player, lokal highscore, installerbar RPM. Licens GPLv3.
- Portræt (vertikal) er låst; landskab understøttes ikke i v1. Input er touch.
  Skærmopløsning ukendt: håndter dynamisk resize inden for portræt.
- Alt spiltekst på ortografisk korrekt dansk. Ingen lyd i v1.
- Senere fler-spiller via netværk er ønsket: én spiller pr. telefon, koblet til en anden
  telefon — ikke lokal 2-spiller på samme skærm. Arkitekturen må ikke udelukke det.

## Hardware-begrænsninger (strukturelle parametre)

Konstateret på enheden: `SdlError: Could not bind EGL API` og dernæst `SIGSEGV (0xb)`
ved OpenGL-init (fejlet EGL-init → near-null-kald).

Derfor, bindende:

1. Ingen EGL/GL-kodevej. Rendering via CPU RGBA32-framebuffer, præsenteret gennem
   Wayland `wl_shm`; SDL2 kun med `SDL_RENDERER_SOFTWARE` (window/input).
2. Spil skriver til et virtuelt framebuffer; præsentationsmodulet er udskifteligt og
   må ikke røres af spillogik. Ingen GPU-antagelser.
3. Ingen hard crash ved init-fejl — kontrolleret exit med tydelig besked.
4. Første milepæl på enheden: "hello pixels" smoke test (én frame via wl_shm/SDL
   software) før gameplay-kode.
5. Ydelse: 540p–720p intern opløsning, heltals-skalering til fuld skærm, 60 fps,
   RAM under 100 MB (hårdt loft, ikke designmål).

## Teknologi

- C++17, CMake, mål `aarch64-linux-gnu`, packaging som RPM. Kun SDL2 (Wayland, software
  renderer, touch). Kode på engelsk.

## Spil

- Løb og hop gennem 2D-baner, nå målet. Banernes retning, samle-objekter og ekstra
  bevægelser afklares af strukturstrategien. Tema: natur og magi.
- Touch-knapper (venstre/højre + hop) i portræt-layout.

## Standardvalg ved tvivl (delegeret til strukturstrategien)

- Skærmopløsning ukendt → dynamisk portræt, 540p–720p intern.
- Single-player i v1.
- Asset-stil: procedurtegnede geometriske former (ingen eksterne filer); varm,
  gerne jordfarvet palette.

## Succeskriterier

1. Starter på Jolla Phone 2026 uden EGL-fejl og uden crash.
2. Stabil 60 fps software-renderet gameplay med touch.
3. Installerbar RPM; mindst én komplet bane fra start til mål.

## Ikke-mål for v1

Netværk, online multiplayer, konti, reklamer, køb, 3D, GPU-effekter, lyd.

## 12. Svar til strukturstrategien (spørgsmålene i `docs/strukturstrategi.md` §12)

1. **Samleobjekter:** Ja — én slags i v1: små magiske lysblomster (tema natur/magi), ca.
   hver tredje platform. Hver giver +10 point og en lille partikel-fejring.
2. **Score:** højde nået i meter + 10 pr. blomst. Highscore viser højeste score.
3. **Fald under kamerabunden:** runden slutter straks (ingen ekstra liv) → "Faldt af!"
   → highscore-skærm.
4. **Mål:** portalen øverst på banen. Berøring → "Mål nået!" → highscore-skærm → titel;
   samme bane kan spilles igen.
5. **Baner i v1:** én ("Skovstien"); ingen stigende sværhedsgrad.
6. **Kamera:** kun opad — låst. Fald under kamerabunden er fejlsituationen.
7. **Betjening:** én hånd med højre tommelfinger (som i strukturstrategiens §5.1);
   ingen spejling i v1.
