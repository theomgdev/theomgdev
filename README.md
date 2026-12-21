[![Cahit Karahan — Full-stack engineering, AI agents and project rescue](cover.png)](https://theomgdev.github.io/)

[**Explore the portfolio**](https://theomgdev.github.io/) · [Türkçe](https://theomgdev.github.io/tr/) · [Research](https://theomgdev.github.io/research/) · [Games & 3D](https://theomgdev.itch.io/) · [Résumé](https://theomgdev.github.io/cv/) · [LinkedIn](https://www.linkedin.com/in/omgdev/) · [Email me](mailto:cksoftwaresystems@gmail.com)

I taught myself to code at 12 because I wanted to make a game. Seventeen years later, you can [play one of my worlds](https://theomgdev.github.io/sancak/) in a browser tab.

I work directly with founders and engineering teams. I take over stalled codebases, build AI agents and get software into production. My first question on a rescue project is **“What was the last version that worked?”**

## Inside the studio

| [![Roadside 48 at dusk](roadside.webp)](https://theomgdev.github.io/projects/freelance/#assets) | [![A lakeside settlement built with First Ember](ember.webp)](https://theomgdev.itch.io/first-ember) |
|:---|:---|
| **Roadside 48** · I built two animated tow trucks and a roadside garage. [Look inside the cab](https://theomgdev.github.io/projects/freelance/#assets) or [watch the trailer](https://www.youtube.com/watch?v=WCe09R_GWCw). | **First Ember** · 204 models, three levels of detail, an offline 3D atlas and a playable quest. [Try six free props in your engine](https://theomgdev.itch.io/camp-at-dusk). |

I built [Azade 48](https://www.cgtrader.com/3d-models/vehicle/truck/animated-vintage-tow-truck-with-custom-fleet-livery-azade-48) with 1,758 editable parts. Want to put your own name on the truck? The second GLB leaves the doors blank. [Browse my Blender models on CGTrader](https://www.cgtrader.com/designers/omgdev).

## [Draw a digit with OdyssNet](https://theomgdev.github.io/OdyssNet/#playground)

Draw a digit in your browser and step through ten rounds of inference. The demo model scored 98.45% on the 10,000 MNIST test images. [Explore the PyTorch implementation](https://github.com/theomgdev/OdyssNet).

## [Three papers with code](https://theomgdev.github.io/research/)

I gave two 800-neuron networks the same memory task. My rule recalled a cycle of 9 patterns. Centred Hebb recalled 195. [Change the network size](https://theomgdev.github.io/research/) or [run the UTI experiments](https://github.com/theomgdev/UTI).

- **[EMNS](https://github.com/theomgdev/EMNS)** · I added weights that could never affect the answer. Why did the network protect them from mutation?
- **[Who Put This Here?](https://theomgdev.github.io/who-put-this-here/)** · When a rule accidentally blocks a legitimate request, does explaining its purpose help the model?

## [How I work with teams](https://theomgdev.github.io/teams/)

**Leading a release.** I led the intern team behind [Kentin Hikayeleri](https://theomgdev.github.io/projects/kentin-hikayeleri/). I wrote 20 user scenarios. We shipped an Android guide that could reopen saved stories when the signal dropped.

**Teaching.** I volunteered to teach C and C++ to about 20 students. We later moved to C#, Unity and Blender. [Try a short lesson on generating walls](https://theomgdev.github.io/teams/#teaching) based on my [merged LifeEngine contribution](https://github.com/MaxRobinsonTheGreat/LifeEngine/pull/77).

**Joining an existing codebase.** I extended the world event editor in [LifeEngine Extended](https://github.com/SuperSpaceEye/LifeEngineExtended/pull/33) with two operations and handled the zero divisor case. The maintainer merged the change.

## Three questions you can test

| [![LLM Edge Bench graph editor](bench.webp)](https://theomgdev.github.io/llm-edge-bench/) | [![The river valley in Sancak](sancak.jpg)](https://theomgdev.github.io/sancak/) | [![Trading activity in DollarBars](bars.webp)](https://theomgdev.github.io/DollarBars/) |
|:---|:---|:---|
| **Can a model recover from a wrong answer?** Score a pair of replies blind, then reveal the models. | **What can one seed generate?** Sail between medieval harbours and take your save offline. | **What if a chart measured activity instead of time?** Replay a session and test a DollarScript strategy with simulated orders. |
| [Run LLM Edge Bench](https://theomgdev.github.io/llm-edge-bench/) · [Code](https://github.com/theomgdev/llm-edge-bench) | [Play Sancak](https://theomgdev.github.io/sancak/) · [itch.io](https://theomgdev.itch.io/sancak) · [Code](https://github.com/theomgdev/sancak) | [Try DollarBars](https://theomgdev.github.io/DollarBars/) · [Growth Compass study](https://theomgdev.github.io/projects/dollarbars/#growth-compass) |

## Three codebases I came back to

**[The Key · 2023 → 2026](https://theomgdev.github.io/projects/the-key/)** — I rebuilt my Java planner with habits, focus sessions and weekly reviews. The original APK was 3,251,978 bytes. [v2.0.12](https://github.com/theomgdev/The_Key/releases/tag/v2.0.12) fits in 295,662 bytes, 91% smaller. [Try the planner](https://theomgdev.github.io/The_Key/).

**[BaşarSoft OL · 2023 → 2026](https://theomgdev.github.io/sample-ol/)** — I built an ASP.NET API for editing routes in 2023. The browser could only create and list them. Now you can drop GeoJSON onto the map, drag a vertex, undo a change and export the route. [See the round-trip tests](https://github.com/theomgdev/sample-ol/blob/master/Tests/geojson.py).

**[Charlie7 · 2024 → 2026](https://theomgdev.github.io/projects/charlie7/)** — How far can a statistical language model go without a neural network? On Tiny Shakespeare, the reconstructed original rule took 4.74 bits per character. My new frozen model took 2.12. [Train it in your browser](https://theomgdev.github.io/Charlie7/).

## Behind the builds

- **[DollarBars](https://theomgdev.github.io/DollarBars/)** — Press **G** to explore Growth Compass. My [21-market backtest](https://github.com/theomgdev/DollarBars/blob/main/research/allocation/README.md) runs the same allocation code as the app. It also shows where a simple 50% allocation did better.

- **[Basira](https://theomgdev.github.io/basira/)** — Watch the conveyor demo to see how a Python automation tool can use motion to decide where to read the screen first.

- **[OdyssNet](https://github.com/theomgdev/OdyssNet)** — Moving part of the knowledge table off the GPU cut peak VRAM from 3.00 to 1.49 GiB in one 2,000-step run on my RTX 3060 Ti. [See the measurements and cache caveat](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-memory-arms.md).
- **[Independent work](https://theomgdev.github.io/projects/freelance/)** — Inspect a Blender wireframe or try a WooCommerce stock display. Both started with a question about the person who would use the result.

[Browse the project archive](https://theomgdev.github.io/projects/) · [See experiments in progress](https://theomgdev.github.io/lab/) · [How I evaluate agents](https://theomgdev.github.io/ai-engineering/)

## Have a project stuck before launch?

[Send me the last thing that worked, the current failure and your target date.](mailto:cksoftwaresystems@gmail.com?subject=Project%20rescue) A short description is enough. [See how I approach a rescue](https://theomgdev.github.io/project-rescue/).

[Ekiple nasıl çalışıyorum?](https://theomgdev.github.io/tr/ekiple-calisma/)

**Projen yarım mı kaldı?** [Nasıl devraldığımı incele](https://theomgdev.github.io/tr/proje-kurtarma/) veya [R10 üzerinden yaz](https://www.r10.net/profil/153056-omgdev.html).
