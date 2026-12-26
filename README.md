# AWS re:Invent 2026 Session Catalog

Browse the AWS re:Invent 2026 agenda in a searchable, bookmarkable page:

**[Open the live catalog](https://binshi.github.io/aws-reinvent-2026/)**

## Features

- Search sessions by title, code, speaker, topic, service, or schedule.
- Filter by session type, level, topic, and AWS service. Sessions starting with `SNR` are also available under **Senior Leaders**.
- Limit results to sessions with a verified YouTube recording, or browse unique recordings in the **Videos** view.
- Select **Only with slides** to find presentations, then open **Slides (PDF)** on a session. Combine it with **Only with YouTube video** to find both resources.
- Save sessions to a browser-local watchlist; export it to JSON or import it in another browser.
- Mark sessions as **Watched** and use **Hide watched** to skip them. Watched marks are private to your browser.
- Collapse repeated recordings and duplicate session listings into one result. Open **Session details** to see the other codes and schedules grouped with it. Separate event-service schedule entries remain listed.
- Link directly to recordings published after December 1, 2026. Sessions without a verified recording offer a YouTube search instead.
- Open **Key learnings** on a session with a recording to read a summary of the talk, the main points with timestamps that open the video at that moment, and takeaways. Search also matches the summary text.

The catalog contains 2,181 entries after deduplication and 925 distinct linked recordings. As of December 22, 2026, 1,279 entries link to 1,251 distinct slide decks. Repeated sessions can share a deck. Session times are shown in Las Vegas local time.

## Use locally

Download or clone this repository and open `index.html` in a modern browser. The page is self-contained and requires no build step or server.

Your watchlist and watched marks are stored only in that browser's local storage. They are never uploaded, so other visitors cannot see them. Use **Export bookmarks** to save both to a JSON file before clearing browser data or switching browsers, then **Import** it elsewhere. Older watchlist exports still import.

## Deployment

GitHub Pages is deployed from the repository root by [`.github/workflows/pages.yml`](.github/workflows/pages.yml) whenever a commit is pushed to `main`. The workflow can also be started manually from the repository's Actions tab.

## Source

Session information is based on the [AWS re:Invent 2026 event catalog](https://registration.awsevents.com/flow/awsevents/reinvent2026/eventcatalog/page/eventcatalog). Recording links and publication dates are checked against YouTube; unverified search results are labeled as such in the page.

Key learnings are AI-generated from each recording's YouTube captions. They summarize only what the speakers said, so they can differ from the catalog abstract and may contain mistakes. Check the recording before relying on a detail.

Slide links point to public PDFs from [AWS Events Content](https://aws.amazon.com/events/events-content/). The catalog does not host the files. Downloads that were inaccessible or could not be matched to a session are omitted.
