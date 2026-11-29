# Bugs

What goes wrong and is not fixed yet. A bug fixed leaves this file with its fix, which
has a test that fails without it. Decisions where no clear rule says what is right are
in CAVEATS.md.


## In mtk

### Windows

A window the client makes past 32767 pixels a side, or past 2 GiB of buffer, at
scale 1 gets a buffer cut to that size, the width first: the window is shown that
much smaller, without its right and bottom. `mtk_window_size` and the paint callback
keep the full size, and a fixed window tells it the compositor as its minimum and
maximum. A size from a configure stops at `MTK_MAX_SIZE` and is never cut.


## Outside mtk

Each with the program and version it was seen with, and where it is fixed upstream.

None known.
