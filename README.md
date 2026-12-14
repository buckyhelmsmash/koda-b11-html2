# Chessboard

A classic 8x8 chessboard rendered as a single, dependency-free HTML page.

![Chessboard preview](preview.png)

## How it works

The board is built with a plain `<table>` in [`index.html`](index.html):

- 8 rows (`<tr>`), each containing 8 cells (`<td>`).
- Alternating cells are colored with the `bgcolor` attribute: `white` and `black`.
- Each row flips the starting color, which produces the checkered pattern.
- A black page background and white heading frame the board.
