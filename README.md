# Prime Editing Interactive Animation

A self-contained, single-file HTML/SVG interactive animation explaining **CRISPR prime editing**—contrasting classic wild-type Cas9 double-strand breaks (DSBs) with single-strand nicking, pegRNA-guided reverse transcription, constant-length branch-migration flap equilibration, mismatch repair (MMR) competition, and modern prime editor enhancements (`epegRNA`, `PE3`, `PE4/PE5`, `PE6`, and `PE7`).

- **Interactive web app:** Launch live via GitHub Pages at <https://ktheis.github.io/CRISPR-prime-editing/>, or open [`prime_editing_animation.html`](prime_editing_animation.html) directly in any modern browser (no external dependencies or build step required).
- **YouTube videos:**
  - Silent two-pass animation: <https://youtu.be/EAhltcLH-nI>
  - Walkthrough & discussion: <https://www.youtube.com/watch?v=OzFU5_yCu8o>
- **YouTube companion files:** [`prime_editing_captions.srt`](prime_editing_captions.srt) (timed closed captions) and [`youtube_description_chapters.txt`](youtube_description_chapters.txt) (description and chapter timestamps).
- **Design & iteration log:** [`conversation.md`](conversation.md) documents the full human–AI conversation used to design, build, and refine the animation.

## Features & Controls

- **16:9 vector stage (`1280×720`)** designed for classroom projection, Proteopedia accompaniment, or screen recording.
- **Playback controls:** Play/Pause (`Space`), Previous/Next step (`←` / `→`), continuous timeline scrubber with chapter ticks, variable speed (`0.5×`–`2.0×`), and Loop.
- **Layer toggles:**
  - **Show Proteins:** Toggle off to view pure nucleic-acid choreography (DNA, pegRNA, and nicking sgRNA).
  - **Show PE Variants (epegRNA, PE3–PE7):** Compare the core prime editing mechanism against the full engineered toolkit.
  - **Detailed Labels:** Show or hide auxiliary protein labels.
  - **🔍 Zoom (`Z`):** Switches the SVG `viewBox` (`192 96 896 504`, exact 16:9) and hides the header/footer bars for full-resolution vector close-ups.
- **Timing & YouTube Chapters Inspector:** Adjust per-step durations live and copy auto-updated YouTube chapter timestamps.

## Citation & Attribution

The visual layout and color scheme are adapted from the prime editing schematic in:

> Lee, J., Kweon, J., & Kim, Y. (2025). Emerging trends in prime editing for precision genome editing. *Experimental & Molecular Medicine*, 57(7), 1381–1391. <https://doi.org/10.1038/s12276-025-01463-8>

## License

All original content in this repository—including [`prime_editing_animation.html`](prime_editing_animation.html), [`prime_editing_captions.srt`](prime_editing_captions.srt), [`youtube_description_chapters.txt`](youtube_description_chapters.txt), [`README.md`](README.md), and [`conversation.md`](conversation.md)—is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** license. See [`LICENSE`](LICENSE) or <https://creativecommons.org/licenses/by-sa/4.0/> for details.
