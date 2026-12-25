# Universal Music Studio — Suno Prompt Architect

**Current version: 2.0**

A responsive, standalone HTML prompt builder for designing detailed music-generation prompts for Suno. It supports multigenre composition, detailed arrangement controls, vocal characterization and short-form commercial music formats.

## What's new in version 2.0

- Added a customizable target-duration field in **Approximate Target Duration**, with time entry in minutes and seconds.
- Added dedicated creative modes for:
  - **Jingles and sonic branding:** sung or instrumental jingles, brand names, slogans, musical hooks, calls to action and audio signatures.
  - **Instrumental corporate themes:** professional brand identity music, institutional themes and corporate presentation music without vocals.
  - **Commercials and advertising:** music beds for product and service campaigns, advertising spots, voice-over support and calls to action.
  - **Reels and short-form video:** immediate hooks, compact arrangements, transitions aligned to edits and loop-friendly endings.
- Integrated the new duration and production-format variables into the standard Suno prompt outputs: **Style**, **Lyrics** and **Exclude**.

## Main features

### Music creation and Suno prompts

- Multi-genre prompt building and genre fusion.
- Controls for tempo, key, energy, mood and groove.
- Expanded genre and subgenre catalog, including extensive **Regional Mexican** coverage: norteño, norteño sax, banda sinaloense, mariachi, ranchera, corridos, corridos tumbados, sierreño, campirano, huapango, grupero, duranguense and tecnobanda.
- Custom text fields for user-defined genres and subgenres.
- Detailed instrumentation across strings, brass, woodwinds, synthesizers, bass, guitars, keyboards and percussion.
- Regional Mexican instruments, including accordion, bajo sexto, bajo quinto, requinto, tololoche, tuba, tambora, tarola and clarinets.
- Dynamic song-structure controls, arrangement directions and custom structure text.
- Vocal modes, including female, male, duet, instrumental and wordless harmonic choir.
- Vocal register controls, including chest/modal, head, mixed, falsetto, belting, lyrical/classical, whistle and vocal fry.
- Tessitura and voice-type options, plus a custom vocal range field for explicit note boundaries, for example `A3–E5`.
- Original lyric direction and a dedicated field for user-provided lyrics.
- Separate **Style**, **Lyrics** and **Exclude** prompt outputs.
- Quick-pick buttons in **Exclude** to add unwanted styles and elements.
- Presets, light/dark themes and customizable colors.
- Import/export of prompt configurations.

### Duration and production formats

- Custom target duration using minutes and seconds.
- Quick duration choices for common short and long formats.
- Dedicated prompt direction for jingles, corporate instrumental themes, commercials and reels.
- Musical direction can be tailored to the intended use, brand identity, message, vocal presence and video-editing context.

## Prompt deliverables

The application retains the standard three-part Suno output:

- **Style:** genre, mood, tempo, instrumentation, arrangement, vocal delivery, production and target-duration guidance.
- **Lyrics:** user-provided lyrics or lyric-generation direction, including jingle and advertising copy requirements where applicable.
- **Exclude:** styles, instruments, vocal characteristics and other elements to avoid.

The application does not generate or submit music directly; it creates prompts for the user to copy into Suno.

## Run locally or host

The application is a standalone static HTML page.

1. Download the **Universal Music Studio — Version 2.0** HTML file.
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
- Current application release: **Universal Music Studio — Version 2.0**
- Expected deployment filename: **`index.html`**
- Prompt target: **Suno**
