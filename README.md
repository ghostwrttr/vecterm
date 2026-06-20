# **Vecterm**: real time binary stream plotter

Why? When writing high-performance numerical engines or algorithms, the code runs quick. But verifying if it's working or converging forces a frustrating choice.
Do you...

* Create a deluge of print statements? `stdout` works, but it moves too fast, ruins scrollback, and makes it impossible to see trends or spikes.
* Resort to heavy GUI contexts? Pull in a GUI or graphical plotting library, forcing you to break the development flow, introduce rendering overhead, and add dependencies.

Current solutions exist but they are limited and/or archaic. We can do better.

**Vecterm** abandons static text streams for an interactive, modal CLI layout inspired by modern terminal tools. It [will] feature:

* **Multi-panel subplots**: split the screen into vertical/horizontal grid panes to monitor many channels simultaneously.
* **Modal interactivity**: hit spacebar to freeze the stream, allowing panning and zooming through the buffered data for closer inspection.
* **Braille canvas density**: use Unicode Braille patterns to map a 2x4 sub-pixel dot matrix to each text cell, increasing the visual resolution beyond previous tools that were limited to characters like `#`, `*`, or `/`.
