# Universal Music Studio — Suno Prompt Architect

**Current version: 2.2**

A responsive, standalone HTML prompt builder for designing detailed music-generation prompts for Suno. It supports multigenre composition, detailed arrangement controls, vocal characterization and short-form commercial music formats.

## What's new in version 2.2

- Added **Hindi, German and Russian** as vocal-language choices.
- Added language-specific generation guidance:
  - **Hindi:** Devanagari script, natural native pronunciation and idiomatic prosody.
  - **German:** natural pronunciation, clear consonants and idiomatic phrasing.
  - **Russian:** native pronunciation, accurate stress placement and idiomatic phrasing.
- Organized the genre and subgenre selectors into thematic groups so long lists are easier to browse.
- Preserved the entire existing catalog while grouping it; no genre or subgenre entries were removed.
- The catalog remains at **309 genres and 598 subgenres**.
- Genre and subgenre groups include electronic/dance, pop and Asian pop, rock and metal, hip-hop/R&B/soul, jazz/blues/funk/disco, Latin/urban/Caribbean, Regional Mexican, country/folk/Americana, African music, South Asian and Middle Eastern music, East Asian music, European/world traditions, classical/orchestral/soundtracks, gospel/spiritual/children's music, and corporate/commercial production music.

## What's new in version 2.1

- Improved popup and floating-menu layering so interface panels, including the color-customization menu, appear above surrounding cards instead of being obscured.
- Adjusted stacking contexts and popup positioning for more reliable behavior across desktop and smaller screens.
- Expanded the musical catalog to 309 genres and 598 subgenres.
- Added broader coverage across electronic music, rock and metal, Asian pop, hip-hop, R&B, Latin music, Brazilian and Caribbean styles, African and Asian traditions, folk music, classical music and soundtracks.
- Expanded regional and stylistic variants, while retaining the dedicated Regional Mexican selections.
- Improved the dependent subgenre selector data so shared genre options are not unnecessarily repeated between the primary and secondary genre selectors.

## What's new in version 2.0

- Added a customizable target-duration field in **Approximate Target Duration**, with time entry in minutes and seconds.
- Added dedicated creative modes for:
  - **Jingles and sonic branding:** sung or instrumental jingles, brand names, slogans, musical hooks, calls to action and audio signatures.
  - **Instrumental corporate themes:** professional brand identity music, institutional themes and corporate presentation music without vocals.
  - **Commercials and advertising:** music beds for product and service campaigns, advertising spots, voice-over support and calls to action.
  - **Reels and short-form video:** immediate hooks, compact arrangements, transitions aligned to edits and loop-friendly endings.
- Integrated duration and production-format variables into the standard Suno prompt outputs: **Style**, **Lyrics** and **Exclude**.

## Main features

### Music creation and Suno prompts

- Multi-genre prompt building and genre fusion.
- Controls for tempo, key, energy, mood and groove.
- Expanded international genre and subgenre catalog, organized into themed selector groups.
- Extensive **Regional Mexican** coverage, including norteño, norteño sax, banda sinaloense, mariachi, ranchera, corridos, corridos tumbados, sierreño, campirano, huapango, grupero, duranguense and tecnobanda.
- Custom text fields for user-defined genres and subgenres.
- Detailed instrumentation across strings, brass, woodwinds, synthesizers, bass, guitars, keyboards and percussion.
- Regional Mexican instruments, including accordion, bajo sexto, bajo quinto, requinto, tololoche, tuba, tambora, tarola and clarinets.
- Dynamic song-structure controls, arrangement directions and custom structure text.
- Vocal modes, including female, male, duet, instrumental and wordless harmonic choir.
- Vocal-language choices covering Latin American and neutral Spanish, English, Portuguese, French, Italian, Hindi, German and Russian.
- Hindi lyric guidance uses Devanagari script with natural pronunciation and prosody; German and Russian prompts include language-specific pronunciation and phrasing guidance.
- Vocal register controls, including chest/modal, head, mixed, falsetto, belting, lyrical/classical, whistle and vocal fry.
- Tessitura and voice-type options, plus a custom vocal range field for explicit note boundaries, for example `A3–E5`.
- Original lyric direction and a dedicated field for user-provided lyrics.
- Separate **Style**, **Lyrics** and **Exclude** prompt outputs.
- Quick-pick buttons in **Exclude** to add unwanted styles and elements.
- Presets, light/dark themes and customizable colors.
- Import/export of prompt configurations.

### Duration and commercial production formats

- Custom target duration using minutes and seconds.
- Quick duration choices for common short and long formats.
- Dedicated prompt direction for jingles, corporate instrumental themes, commercials and reels.
- Musical direction can be tailored to the intended use, brand identity, message, vocal presence and video-editing context.
- Brand and campaign moods can be expressed through the selected genre, instrumentation, arrangement and production direction.

## Prompt deliverables

The application retains the standard three-part Suno output:

- **Style:** genre, mood, tempo, instrumentation, arrangement, vocal delivery, production and target-duration guidance.
- **Lyrics:** user-provided lyrics or lyric-generation direction, including jingle and advertising copy requirements where applicable.
- **Exclude:** styles, instruments, vocal characteristics and other elements to avoid.

The application does not generate or submit music directly; it creates prompts for the user to copy into Suno. It does not include a separate Mozart AI deliverable.

## Run locally or host

The application is a standalone static HTML page.

1. Download the **Universal Music Studio — Version 2.2** HTML file.
2. To publish it on this repository, upload the application file to the repository root and name it **`index.html`**.
3. Open `index.html` locally in a modern browser, or serve the folder with Apache, Nginx or another static web server.

## GitHub Pages

After `index.html` has been committed to the repository:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/(root)`**.
4. Save the settings.

The published site will be available at:

[https://hp1crmserver.github.io/music-prompt/](https://hp1crmserver.github.io/music-prompt/)

## Project

- Repository: [hp1crmserver/music-prompt](https://github.com/hp1crmserver/music-prompt)
- Current application release: **Universal Music Studio — Version 2.2**
- Expected deployment filename: **`index.html`**
- Prompt target: **Suno**
