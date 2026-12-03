# FundsXML Insights – Video Series

Three video series about [FundsXML](https://www.fundsxml.org), the open standard for fund data exchange:

- **FundsXML for business**: six films for business readers, management and project leads
- **FundsXML for developers**: nine films for developers, data teams and IT, shown in
  [FreeXmlToolkit](https://freexmltoolkit.org)
- **FundsXML in production**: five films on running FundsXML in real systems, with a complete example to download:
  [fundsxml/examples → PostgreSQL_End_to_End](https://github.com/fundsxml/examples/tree/main/PostgreSQL_End_to_End)

Every film is marked with its audience, by colour and label on the title card and on every slide:

| Audience | Colour | Films |
|---|---|---|
| **For business**: management, business and project leads, operations | orange | 1–6, 20 |
| **For data specialists**: work with the files in tools | blue | 7–14 |
| **For engineers**: software and data engineers, database developers, architects | violet | 15–19 |

The player page can filter the films by audience. Every MP4 file carries its metadata: title, series, episode,
audience, description with its topics, licence and a note on the AI-generated narration.

New films are added as they are finished.

Watch them on the player page: <https://fundsxml.github.io/videos/>.

## What is here

| Path | Content |
|---|---|
| `en/NN-<id>.mp4` | the films, English, 1920×1080 |
| `en/NN-<id>.vtt` | subtitles (WebVTT) |
| `en/NN-<id>-chapters.vtt` | chapter marks |
| `posters/NN-<id>.jpg` | preview images |
| `videos.json` | the list of series and films with titles, audiences, descriptions, durations and chapters |
| `index.html` | the player page served by GitHub Pages |
| `wp-widget.html` | the same player as one HTML block for the fundsxml.org WordPress site |

Each series is also available as one film with chapters in the
[releases](https://github.com/fundsxml/videos/releases).

All examples use the fictional sample files of [fundsxml/examples](https://github.com/fundsxml/examples)
(`FundsXML_Files/4.2.9/realistic`): the companies, funds, securities and identifiers are made up.

## How the films are made

The films are generated with the video pipeline of FreeXmlToolkit (`scripts/make-video.py`): storyboards with the
narration, speech from a local text-to-speech model, the picture from the real application driven by a scenario,
and the cut by ffmpeg. `scripts/publish-videos.py` there writes the contents of this repository.

## AI-generated content

These films contain AI-generated content, labelled in line with Article 50 of the EU AI Act and the Commission's
Code of Practice on transparency of AI-generated content:

- **Narration:** a synthetic voice (Piper text-to-speech, voice `en_US-lessac-high`, run locally). It does not imitate
  a real person.
- **Text and editing:** written and cut with AI support; every narration text was reviewed and approved by a person
  before recording.
- **Picture:** real screen recordings of the application. Nothing in the footage is generated or altered.

The label is shown on the title card at the start of every film, next to the player, and in the closing disclaimer.
Every MP4 file also carries it in its metadata (`comment`).

## Disclaimer

These videos are for training purposes only and are not legal, regulatory or investment advice. The official
FundsXML documentation and the applicable regulations are binding. Narration and editing are AI-generated; the
videos show the real application.

## License

The videos, subtitles, chapters and preview images are licensed under
[Creative Commons Attribution 4.0 International](LICENSE-CC-BY-4.0.txt) (CC BY 4.0). The player code
(`index.html`, `wp-widget.html`) is licensed under the [Apache License 2.0](LICENSE-APACHE-2.0.txt). The FundsXML
name and logo belong to FundsXML.
