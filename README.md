# humanizer-link

A fixed address for the Humanizer dashboard: https://aashishbharti04.github.io/humanizer-link/

The dashboard runs on its owner's computer and is reached through a Cloudflare quick link that changes every time it starts. `start-online.ps1` in the Humanizer project rewrites `index.html` here with the new link and pushes it, so this address always forwards to the current one. The page holds no code and no keys; the dashboard itself asks for a password.
