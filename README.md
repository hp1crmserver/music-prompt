# Universal Music Studio — Suno Prompt Architect

**Current documented version: Beta 1.1**

A responsive, standalone HTML prompt builder for creating detailed, structured music-generation prompts for Suno, with a separate output package for Mozart AI. The interface is designed for desktop, tablet and mobile use.

## What's new in Beta 1.1

- Added an integrated favicon and reorganized header layout.
- Improved responsive behavior across screen sizes.
- Expanded the genre and subgenre catalog with international styles and more detailed musical classifications.
- Added extensive **Regional Mexican** coverage, including norteño, norteño sax, banda sinaloense, mariachi, ranchera, corridos, corridos tumbados, sierreño, campirano, huapango, grupero, duranguense and tecnobanda.
- Added custom text fields for user-defined genres and subgenres.
- Expanded instrumentation choices across the available instrument families, including strings, brass, woodwinds, synthesizers, bass, guitars, keyboards and percussion.
- Added more instrument choices associated with Regional Mexican arrangements, such as accordion, bajo sexto, bajo quinto, requinto, tololoche, tuba, tambora, tarola and clarinets.
- Expanded dynamic song-structure controls with additional sections, arrangement directions and custom structure text.
- Added quick-pick buttons in the **Exclude** section to append unwanted styles and elements to the exclusion prompt.
- Added a dedicated **Mozart AI** output package, with separate composition, lyric, layer and refinement prompts.
- Added advanced vocal controls for **vocal register** and **vocal range/tessitura**, including user-defined note ranges.

## Main features

### Music creation and Suno prompts

- Multi-genre prompt building and genre fusion.
- Controls for tempo, key, energy, mood and groove.
- Detailed instrumentation and arrangement options.
- Vocal modes, including female, male, duet, instrumental and wordless harmonic choir.
- Original lyric direction and a dedicated field for user-provided lyrics.
- Song structure, dynamics, transitions and production settings.
- Separate **Style**, **Lyrics** and **Exclude** prompt outputs.
- Presets, light/dark themes and customizable colors.
- Import/export of prompt configurations.

### Vocal characterization

- Vocal register choices, including chest/modal, head, mixed, falsetto, belting, lyrical/classical, whistle and vocal fry.
- Ability to specify register transitions and vocal delivery.
- Tessitura and voice-type options across lower, middle and higher voice categories, including bass, baritone, tenor, contralto, alto, mezzo-soprano, soprano and coloratura soprano.
- Custom vocal range field for explicit note boundaries, for example `A3–E5`.

### Mozart AI deliverables

The dedicated **Mozart AI** tab prepares a copy-ready prompt package organized into:

- **Create:** the main composition brief, describing the musical direction and arrangement.
- **Lyrics:** the lyric content in a separate output.
- **Layers:** individual instructions for musical layers such as drums, bass, harmony, keyboards, melody, guitars, regional instruments, synthesizers and vocals.
- **Refinement:** additional prompts to revise a section, strengthen the instrumental identity or refine the ending.

The Mozart AI package is generated locally for copying into the corresponding workflow. The HTML tool does **not** connect to Mozart AI through an API or automatically submit prompts to that service.

## Run locally or host

The application is a static HTML page.

1. Download the **Universal Music Studio — Beta 1.1** HTML file.
2. To publish it on this repository, upload the file to the repository root and name it **`index.html`**.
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
- Application release documented here: **Universal Music Studio — Beta 1.1**
- Expected deployment filename: **`index.html`**
