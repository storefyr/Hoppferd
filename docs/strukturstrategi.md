# Strukturstrategi — Hoppferd

Læs først `docs/vision.md` og `docs/kontekstafklaring.md`. Dette dokument låser alle
åbne spørgsmål fra visionen og beskriver en struktur, der kan oversættes direkte til
C++17 uden yderligere konceptuel afklaring. Kode og kommentarer på engelsk; al
skærmtekst på dansk (samlet i én fil, se §2).

## 0. Låste beslutninger (afklarer visionens "ikke låst"-punkter)

| Spørgsmål | Beslutning |
|---|---|
| Banernes retning | **Vertikal opad.** Kameraet følger kun opad. Fald under kamerabunden = runden slut. |
| Samle-objekter | **Lysblomster** (glødende blomster, magi-tema). Hver giver **+10** point. |
| Bevægelser ud over hop | **Løb venstre/højre** (altid) + **hop-knap**. Spring-platforme (natur/magi) giver ekstra kraftigt, deterministisk hop. |
| Mål | En **portal** øverst på banen. Berøring → tilstanden MÅL. |
| Score | `score = højde nået i meter + 10 × lysblomster`. 1 m = 48 px (referenceopløsning). |
| Indhold i v1 | Én håndskrevet bane ("Skovstien"), ét lokalt highscore (bedste score). |

## 1. Arkitektur — lagdeling

```
main.cpp
  └─ core::App            (boot, fejlkontrol, hoved-loop, resize, smoke test)
       ├─ core::IPlatform (interface) → core::SdlPlatform   (SDL2, software, touch)
       ├─ core::FixedStepper                                  (fast tick)
       ├─ core::InputMapper                                   (touch → InputState)
       └─ game::Game                                          (tilstandsmaskine)
            ├─ game::World  (spillogik: player, platforme, kamera, score)
            │    └─ game::physics, game::level  — rene funktioner, ingen SDL
            ├─ game::states (TITLE / PLAYING / GOAL / HIGHSCORE)
            └─ render::draw + render::font + render::palette
                 └─ skriver kun til core::Framebuffer (RGBA32)
```

Bindende principper (fra kontekstafklaringen):

1. **Spillogik må aldrig røre SDL, EGL eller præsentation.** Al rendering går gennem
   `core::Framebuffer`; `IPlatform::present(fb)` er udskiftelig.
2. **Deterministisk simulation:** al spillogik kører på fast tick (1/60 s) med faste
   konstanter — aldrig væg-ur eller frame-tid i fysik. Dette sikrer stabil
   spring-kadence i software-renderet miljø og muliggør senere lockstep-netværk.
3. Ingen GPU-antagelser nogen steder. Ingen hard crash ved init-fejl.

## 2. Filstruktur

```
CMakeLists.txt                    C++17, SDL2 via find_package, mål aarch64, CPack RPM
src/main.cpp                      int main(): parse --smoke, App::run()
src/core/framebuffer.hpp          struct Framebuffer { int w,h; std::vector<uint32_t> px; clear() }
src/core/timing.hpp               struct FixedStepper { TICK=1/60s; acc; step(now) → antal ticks (max 5) }
src/core/platform.hpp             interface IPlatform: init(w,h), pollEvents(RawInput&), present(const Framebuffer&), size(), quitRequested()
src/core/platform_sdl.hpp/.cpp    SDL2: window (resizable, portrait), SDL_RENDERER_SOFTWARE,
                                  streaming RGBA32-texture, SDL_RenderSetLogicalSize + SetIntegerScale(true),
                                  SDL touch events (fingerId) + mouse + piletaster som fallback
src/core/input.hpp/.cpp           InputState, TouchZones, InputMapper (se §5)
src/render/palette.hpp            alle farver som constexpr uint32_t (varm jordpalette, §7)
src/render/draw.hpp/.cpp          draw_rect, draw_circle, draw_line, draw_tri, draw_text, blend
src/render/font.hpp/.cpp          indlejret 5×7-pixel-font (A–Z, 0–9, ÆØÅæøå, mellemrum, ! . : - '), draw_text(fb, x, y, scale, str, color, align)
src/game/strings.hpp              ALLE danske skærmtekster som constexpr const char* (én sted)
src/game/types.hpp                Vec2, Rect, enum class PlatformType {Grass, Spring, Moving, Breakable}, konstanter (§8)
src/game/level.hpp/.cpp           Platform, Collectible, Goal, struct Level, Level build_level_01()
src/game/physics.hpp/.cpp         step_player(World&, InputState, ticks) med 2 substeps; kollision
src/game/world.hpp/.cpp           World: player, level, kamera, score, events; step(tick); culling (§4)
src/game/states.hpp/.cpp          enum class StateId {Title, Playing, Goal, Highscore}; IState; 4 state-klasser
src/game/highscore.hpp/.cpp       load/save af highscore-fil (§6)
src/game/game.hpp/.cpp            Game: state-maskine, transition, update(tick, input), render(fb)
tests/smoke.md                    hvordan --smoke køres på enheden (succeskriterium 1)
```

## 3. Logisk flow — spil-loop og spring-kadence

**Hvorfor fast tick:** I et software-renderet miljø varierer frame-tiden. Hvis fysik
brugte frame-tid, ville hoppebuen og dermed "spring-kadencen" ændre sig fra frame til
frame. Med fast tick er hver bue matematisk identisk hver gang.

```
main-loop (enkelttrådet):
  while (!platform.quitRequested()):
    raw = platform.pollEvents()                 // touch/mouse/taster, vindueshændelser
    if (window resized): recompute intern opløsning (§7), genskab texture
    input = inputMapper.map(raw, fb.w, fb.h)    // én InputState pr. frame
    n = fixedStepper.ticksSinceLastCall(now)    // akkumulator, TICK = 1/60 s, max 5 pr. frame
    for i in 1..n: game.update(TICK, input)     // kun fast-tid; overskydende tid droppes (slow-motion, ikke dødsspiral)
    game.render(fb)                             // ingen logik her, kun tegning
    platform.present(fb)                        // integer-skaleret til skærm
```

- **Fysik-substeps:** hver tick deles i **2 substeps à 1/120 s** for at undgå tunneling
  ved højt fald (terminalhastighed 14·U px/tick < platformtykkelse, så 1 substep også
  ville virke — 2 substeps er billigt og sikkert).
- **Ingen interpolering i v1:** tick = 60 Hz = målet; ved 60 Hz-skærm er bevægelsen
  frame-perfekt.
- **Smoke test først:** `hoppferd --smoke` initialiserer platformen, renderer 3 frames
  (gradient + hvid rektangel + teksten "HOPPFERD") og exitter 0. Dette er første
  milepæl på enheden (succeskriterium 1), før gameplay-kode røres.
- **Fejlpolitik:** hver init-trin returnerer bool + besked; ved fejl skrives beskeden
  til stderr (og på skærmen hvis vinduet nåede at åbne) og app exitter kontrolleret
  med exit-kode 1. Ingen undtagelser over grænser, ingen near-null-kald.

## 4. Banearkitektur

### 4.1 Data (alle koordinater i verdens-pixels, y opad; `U = fb.h / 960.0` skalerer alle størrelser)

```cpp
struct Platform {
  float x, y, w;                 // y = platformens overside
  PlatformType type;             // Grass | Spring | Moving | Breakable
  float amp, speed, phase;       // kun Moving: x(t) = x + amp·sin(t·speed + phase)
  float baseX;                   // Moving: udgangspunkt
  int   crumble;                 // Breakable: ticks tilbage før den falder (-1 = hel)
  float fallV;                   // Breakable: aktuel faldhastighed når den falder
};
struct Collectible { float x, y; bool taken; };   // lysblomst, r = 8·U
struct Goal { float x, y, w, h; };                // portal
struct Level {
  float worldW;                  // = fb.w; horisontal wrap ved kanter
  Vec2  spawn;
  Goal  goal;
  std::vector<Platform>    platforms;   // sorteret efter y
  std::vector<Collectible> flowers;
  uint32_t rngSeed;              // kun til kosmetiske partikler/baggrund
};
Level build_level_01();            // "Skovstien": håndskrevet som tabel af rækker
```

### 4.2 Baneformat og tema (natur/magi)

Banen defineres som rækker i stigende y: hver række angiver x, bredde og type.
Temaet bor i **typen**, ikke i grafikken — grafikken er altid procedural geometri:

| Type | Udseende (procedural) | Adfærd |
|---|---|---|
| Grass | grøn mos-flade med mørk kant | landbar, standard |
| Spring | lilla "svampefjeder" | ved landing: `vy = SPRING_V` (kraftigere, fast hop) |
| Moving | rund træstamme, bevæger sig vandret | bærer spilleren (delta-x lægges til) |
| Breakable | tørt blad / krakeleret sten | ved landing: 8 ticks, så falder den væk |

### 4.3 "Skovstien" (v1, én komplet bane start→mål)

- Spawn på en bred startplatform ved y = 0. Målportal ved **y ≈ 3600·U** (≈ 75 m).
- Ca. 45 platforme, lodret afstand **70–110·U**, bredde **90–140·U**, x fordelt så
  banens "sti" zig-zagger inden for verdensbredden.
- Fordeling: ~70 % Grass, ~10 % Spring, ~12 % Moving, ~8 % Breakable. Minst én
  Spring tidligt, så spilleren lærer kadencen.
- Lysblomster: 12 stk., placeret frit eller over udvalgte platforme.
- Alle tal i `build_level_01()` som konstanter/tabel — ingen tilfældighed i layoutet.

### 4.4 Kamera, culling, hukommelse

- Kamera `camY` (nederste synlige world-y). Følg kun opad:
  `camY = max(camY, player.y - 0.55·fbH)`. Ingen nedadrettet follow.
- Død: `player.y < camY - 60·U` → event `Fell`.
- Culling: ved render og kollision medtages kun enheder med
  `y ∈ [camY - 100·U, camY + fbH + 100·U]`. Platforme under `camY - 150·U`
  fjernes ( frigiv hukommelse; listen er lille alligevel).
- RAM: framebuffer ≤ 720×1280×4 B ≈ 3,7 MB; entiteter få hundrede → langt under 100 MB.

## 5. Input-pipeline — touch til bevægelse ("tilgivende")

Tre lag: `IPlatform` (rå hændelser) → `InputMapper` (zoner + multi-touch) → `InputState`
(forbrugt én gang pr. tick af fysikken).

### 5.1 Touch-zoner (fraktioner af framebuffer, portræt)

```
LEFT : x 0.05–0.30, y 0.76–0.96
RIGHT: x 0.34–0.59, y 0.76–0.96
HOP  : x 0.68–0.95, y 0.72–0.97
```

Hver finger (fingerId) tildeles den zone, den lander i, ved `down`; tilstanden
frigøres ved `up`. Flere fingre samtidigt understøttes (LEFT+HOP samtidig).
Zonerne tegnes som runde knapper nederst på skærmen under PLAYING.

### 5.2 InputState og kant-detektion

```cpp
struct InputState {
  bool left, right;      // niveau (holdt)
  bool hopHeld;
  bool hopPressed;       // kant: true i præcis én frame når hop trykkes
};
```

### 5.3 "Tilgivende"-konstanter (forbrugt i fysikken, målt i ticks à 1/60 s)

- **Coyote time:** 6 ticks — hop virker stadig 100 ms efter spilleren har gået af en kant.
- **Hop-buffer:** 6 ticks — tryk lige før landing gemmes og udføres ved landing.
- **Variabelt hop:** slipper man hop-knappen mens `vy > 0.35·JUMP_V`, klippes `vy = 0.35·JUMP_V` (kort hop).
- **Landings-tolerance:** land kun ved fald (`vy < 0`) og når fødder tidligere var
  højst `6·U` over platformens overside; platformens AABB udvides 4·U i hver side.
- **Wrap:** gå ud over venstre/højre kant → spilleren kommer ind fra modsatte side.
- **Mouse/tastatur-fallback** (desktop-udvikling): venstre museknap = hop, piletaster/A+D = løb.

### 5.4 Interface (fremtidssikring mod 2-spiller)

`InputMapper` implementerer `struct InputSource { virtual InputState sample() = 0; }`.
Lokal touch er én kilde; en senere netværkskilde implementerer samme interface, så
`World::step` er uændret.

## 6. Tilstandsmaskine

```cpp
enum class StateId { Title, Playing, Goal, Highscore };
struct IState {
  virtual void enter(Game&) {}
  virtual void update(Game&, const InputState&, int ticks) = 0;  // fast tick
  virtual void render(Game&, Framebuffer&) = 0;
  virtual void exit(Game&) {}
};
```

`Game` ejer præcis én `std::unique_ptr<IState>`; overgang sker via
`Game::requestTransition(StateId)` og håndteres efter `update` (enter/exit samme tick).

### 6.1 Transitions-tabel

| Fra | Begivenhed | Til |
|---|---|---|
| Title | tap eller hop | Playing (ny World, score = 0) |
| Playing | mål-portalen berørt | Goal |
| Playing | spiller falder under kamera | Highscore (banner "Faldt af!") |
| Goal | tap/hop efter ≥ 30 ticks | Highscore (banner "Mål nået!") |
| Highscore | tap/hop | Title |
| (alle) | quit-event fra platform | app exit 0 |

### 6.2 Tilstande

- **Title:** titel "Hoppferd", undertekst "Tryk for at starte", rekord hvis den findes.
- **Playing:** kører `World::step` pr. tick; HUD: score øverst venstre, lysblomst-antal øverst højre; touch-knapper tegnes.
- **Goal:** frosset world bag en portal-banner "Mål nået!" + score.
- **Highscore:** viser ny score og rekord ("Rekord: N"); gemmer nyt rekord ved `enter`
  hvis score > gammel rekord.

### 6.3 Highscore-persistens

- sti: `$XDG_DATA_HOME/hoppferd/highscore.txt`, ellers `~/.local/share/hoppferd/highscore.txt`
  (miljøvariablen `$HOPPFERD_DATA_DIR` overrides først — til test).
- format: én linje `score <int>\n`. Læsefejl → 0, skrivefejl → ignoreres. Aldrig crash.

## 7. Rendering og visuelle aktiver (alle procedural, ingen filer)

- **Intern opløsning (dynamisk portræt):** givet skærm `screenH`:
  `scale = ceil(screenH / 720)`; `fbH = clamp(screenH / scale, 540, 720)`;
  `fbW = fbH · 9 / 16`. Present: `SDL_RenderSetLogicalSize(renderer, fbW, fbH)` +
  `SDL_RenderSetIntegerScale(renderer, SDL_TRUE)` → heltals-skalering til fuld skærm.
  Ved resize beregnes det hele igen. `U = fbH / 960.0`.
- **Framebuffer:** `Framebuffer{w, h, vector<uint32_t> RGBA32}`; renderer-laget skriver
  udelukkende hertil. `present()` kopierer til SDL streaming-texture.
- **Primitiver:** `draw_rect`, `draw_circle(filled)`, `draw_line(tykkelse)`, `draw_tri`,
  alpha-blend for partikler/glow. Ingen tekstur-lookups — kun fylde polygoner/cirkler.
- **Font:** indlejret 5×7 bitmap-font, skaleret med heltalsfaktor (2–4). Dækker A–Z,
  0–9, Æ Ø Å æ ø å, mellemrum, `! . : - '`. Alle strenge i `src/game/strings.hpp`.
- **Palette (varme jordfarver):** himmel gradient `#f7d9a8 → #e8a06a`; fjern-baggrund
  silhuetter i `#b0764a` / `#8a5a3b` (2 parallax-lag, sinus-bakker, seedet pr. bane);
  Grass `#6b8e4e` kant `#4c6b38`; Spring `#c86bd8`; Moving `#8b5a2b`; Breakable `#c9a86a`;
  spiller varm orange `#e07b39`; lysblomst glød `#ffd94a`; portal `#9b59d0` med glow;
  HUD/tekst mørk brun `#3a2a1a`.
- **Tegne-rækkefølge pr. frame:** himmelgradient → parallax lag 1 → lag 2 → platforme
  (cullet) → lysblomster → portal → spiller → partikler → HUD → touch-knapper → tilstands-overlay.
- **Partikler:** kun kosmetiske (landing, pluk, mål), max 64 samtidige, seedet RNG —
  aldrig i simuleringslogikken.

## 8. Konstanter (reference: 960 px højde; gang med `U`)

| Konstant | Værdi | Betydning |
|---|---|---|
| TICK | 1/60 s | fast simuleringstick |
| SUBSTEPS | 2 | fysik pr. tick |
| MAX_TICKS_PER_FRAME | 5 | anti-spiral |
| GRAVITY | 0.35·U px/tick² | tyngdekraft |
| JUMP_V | 11·U px/tick | hop-hastighed (bue ≈ 173·U ≈ 3,6 m) |
| SPRING_V | 16·U px/tick | spring-platform (bue ≈ 366·U ≈ 7,6 m) |
| MAX_FALL | 14·U px/tick | terminalhastighed |
| MOVE_MAX | 4.2·U px/tick | maks. løbehastighed |
| ACCEL | 0.5·U px/tick² | acceleration (luft og jord) |
| FRICTION | ×0.86 pr. tick ved ingen input | standsning |
| COYOTE_TICKS | 6 | hop efter kant |
| JUMP_BUFFER_TICKS | 6 | for tidligt hop |
| JUMP_CUT | 0.35·JUMP_V | variabelt hop ved tidligt slip |
| LAND_TOL | 6·U | landingstolerance opad |
| SIDE_FORGIVE | 4·U | AABB-udvidelse sideværts |
| PLAYER_W / PLAYER_H | 30·U / 38·U | spillerstørrelse |
| PX_PER_M | 48 | score-enhed |
| DEATH_MARGIN | 60·U under camY | død |
| FLOWER_R | 8·U, FLOWER_SCORE | 10 | samleobjekt |
| BREAKABLE_DELAY | 8 ticks | før breakable falder |
| GOAL_Y (bane 1) | ≈ 3600·U | portalen |
| INTERNAL_H_MIN/MAX | 540 / 720 | intern opløsning |

## 9. Ydelse og RAM

- Mål: 60 fps ved 540–720p software-rendering. Budget pr. frame: sim < 1 ms
  (få hundrede AABB-tjek kun i kameravinduet), tegning < 8 ms (få tusinde fylde
  pixels-overtræk; parallax pre-beregnes pr. resize som to linje-arrays).
- Enkelttrådet; ingen allokering i render-loop (partikler i fast pool, strenge i HUD
  formateres til en lille ringbuffer af char).
- RAM < 100 MB: framebuffer ~3,7 MB + entiteter + font — med bred margin.

## 10. Sporbarhed til succeskriterier

1. *Starter uden EGL-fejl/crash* → §3 smoke test + §3 fejlpolitik (kontrolleret exit).
2. *Stabil 60 fps software + touch* → §3 fast tick, §7 software-framebuffer, §5 touch-pipeline, §9 budget.
3. *Installerbar RPM, én komplet bane* → §2 CMake/CPack, §4.3 "Skovstien" start→mål.

## 11. 2-spiller i fremtiden (må ikke udelukkes — og gør den ikke)

- Simulering er deterministisk på fast tick (§1.2) → lockstep mellem to enheder er
  mulig uden at ændre `World`.
- Input går gennem `InputSource` (§5.4); netværksinput er blot en ekstra kilde.
- Præsentation er udskiftelig (`IPlatform`) og tilstandsmaskinen er pr. spiller —
  ingen global tilstand i spillogik.
- v1 bygger ingen af delene; strukturen lægger ikke noget i vejen.
