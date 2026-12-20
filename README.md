# Yasir's Game website

Public static site for the developer "Yasir's Game", served by GitHub Pages at https://ryasirabbas-cpu.github.io/.
It holds only public pages: home, Rang Dynasty, support, privacy policy, terms, and `app-ads.txt` for Google AdMob.
No game source code lives here (the game repository is private).

`/app-ads.txt` must stay exactly:

    google.com, pub-5892859845178267, DIRECT, f08c47fec0942fa0

`privacy.html` and `terms.html` are generated from the game's single source (`python tools/build_web.py --html <dir>` in the
game repository); regenerate and re-link them after any policy change. The account deletion form is served only by the game
server and is linked, not copied.
