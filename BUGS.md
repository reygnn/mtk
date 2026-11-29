# Bugs

What goes wrong and is not fixed yet. A bug fixed leaves this file with its fix, which
has a test that fails without it. Decisions where no clear rule says what is right are
in CAVEATS.md.


## In mtk

### Windows

A window past 32767 pixels, or past 2 GiB of buffer, at scale 1 gets a buffer cut to
that size: the window is shown that much smaller, without its right and bottom.


## Outside mtk

Each with the program and version it was seen with, and where it is fixed upstream.

None known.
