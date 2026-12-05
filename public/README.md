# Radio Globe
Spin a night-time globe of live radio stations. Tap a dot to listen; use ◀ ▶ to tune west/east through nearby stations.

## Run it
Browsers block some features from file://, so serve the folder:

    cd radio-globe && python3 -m http.server 8080   # then open http://localhost:8080

Deploy by uploading the folder to any static host (Netlify, Cloudflare Pages, GitHub Pages, Vercel). Must be served over HTTPS so streams (all https) are not blocked.

## Credits and licences
- Station directory: Radio Browser (public domain data, PDDL). Streams belong to their broadcasters; nothing is proxied or recorded.
- globe.gl and three-globe (MIT, Vasco Asturiano); Earth night texture from the three-globe package.
- Station-cleaning rules and the tuning-static idea are adapted from God's Eye View (MIT, Bilawal Sidhu).
