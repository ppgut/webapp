# Santa's Secret Gift Exchange

A lightweight, browser-based tool for organizing a Secret Santa gift exchange. Add participants, optionally lock in assignments, and randomly assign everyone else while ensuring each person gives and receives exactly one gift.

## Features

- Enter one participant per line; duplicate names are detected without regard to letter case.
- Set fixed giver-to-recipient assignments before drawing.
- Optionally avoid two-person swaps.
- Check that a valid assignment is possible before showing the results.
- Copy the assignment list or print it.
- No build step or dependencies: the app is a single static HTML file.

## Use it

Open [`index.html`](./index.html) in a modern web browser, or serve the repository with any static web server. If GitHub Pages is enabled for this repository, you can also use its published site.

1. Enter at least two participant names, one per line, and select **Update participants**.
2. Optionally choose recipients for any fixed assignments.
3. Choose whether to avoid two-person swaps, then select **Make random assignments**.
4. Copy or print the results as needed.

## Privacy

The app runs in your browser and does not send participant names or assignments to a server. Be mindful that copying, printing, or sharing the results can reveal the full assignment list.
