# Credits and third-party notices

Radio Globe's own code is MIT licensed (see LICENSE). It builds on the work below.

## Code

| Project | Use | License |
| --- | --- | --- |
| [globe.gl](https://github.com/vasturiano/globe.gl) v2.46.2, Vasco Asturiano | 3D globe, bundled as `public/vendor/globe.gl.min.js` | MIT, Copyright (c) 2019 Vasco Asturiano |
| [three-globe](https://github.com/vasturiano/three-globe), Vasco Asturiano | Globe layers, included inside globe.gl | MIT, Copyright (c) 2019 Vasco Asturiano |
| [three.js](https://github.com/mrdoob/three.js), mrdoob and contributors | 3D engine, included inside globe.gl | MIT |
| [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view), Bilawal Sidhu | Station-cleaning rules (valid coordinates, working stream, HTTPS MP3/AAC, no HLS), genre-from-tags idea and the tuning-static effect were adapted. No code was copied wholesale. | MIT, Copyright (c) 2026 Bilawal Sidhu |

"God's Eye View" is a trademark of its owners and is not used as this project's name.

## Data

- **Station directory:** [Radio Browser](https://www.radio-browser.info). Directory data is public domain (PDDL 1.0).
- **Audio streams:** owned by their individual broadcasters. Radio Globe never proxies, records or redistributes audio; your browser connects directly to each station, so the broadcaster can see your IP address, and each station's own terms apply.

## Images

`public/vendor/earth-night.jpg` and `public/vendor/night-sky.png` come from the example folder of the three-globe npm package. That package does not state a separate license or source for these images. Before commercial use or a funding application, replace them with images whose terms you can cite, for example NASA Visible Earth or Black Marble imagery (generally public domain, credit NASA).
