# hey, i'm aaron. 👋

Senior Infrastructure Engineer by trade. Bass music by compulsion. Building things at the intersection of sound, light, and infrastructure since before it was cool.

Founder of **[Tech-Noid Systems](https://tech-noid.net)** — a bass music collective, internet radio station, sound system, and general chaos engine running since 2008. Based in West Sacramento, CA. Performing DJ (Autonomic · Halftime DnB · Grey Area) and VJ. NorCal DnB scene.

---

## what i'm actually building

### 🔊 sound & light

**[audiophore](https://github.com/audiophore/audiophore)** — a low-latency Rust bridge from Synesthesia to every light in the room. Hue Entertainment, Nanoleaf, WLED over sACN/DDP, Art-Net DMX, Ether Dream lasers, OSC. Tauri + Svelte native app, pluggable input adapters, mlua scripting. It started as "I want my lights to react to my music" and turned into an actual project. The [brand kit](https://github.com/audiophore/branding) is public too — logos, wordmark, and palette, all reproducibly generated from one `brand.toml`.

**[obs-radio-output](https://github.com/Tech-Noid-Systems/obs-radio-output)** — a native OBS Studio plugin that streams audio straight to Icecast and SHOUTcast. The usual answer is a second encoder app and a virtual audio cable; this is one less thing to babysit mid-set. Public beta on macOS, Linux, and Windows. Lives in the [Tech-Noid Systems](https://github.com/Tech-Noid-Systems) org alongside the radio infrastructure — Kubernetes, Flux GitOps, Icecast, the works.

### 🔬 the bench

Microsoldering and board-level repair — microscope, hot air, thermal camera, and a lot of very small tweezers. The bench is now **[YOLO Electronics Repair](https://yolorepair.com)**, my home-based repair shop in West Sacramento — [yolorepair](https://github.com/yolorepair) on GitHub, @yolo.repair on [Instagram](https://instagram.com/yolo.repair), [Threads](https://www.threads.net/@yolo.repair), and [Facebook](https://www.facebook.com/yolo.repair).

The software that runs it is mine, and the four bench apps are open source under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).

**[benchhud](https://github.com/IamMrCupp/benchhud)** — the bench's command center. Live scope feed, a thermal camera registered right onto the scope image, instrument telemetry, SPI flash dumps, and readings compared against a known-good board — all in one window, and composited to a virtual camera, so it's also the stream. It started as "I want to see which part is overheating without looking away from the scope."

**[bench-parts](https://github.com/IamMrCupp/bench-parts)** — the parts and test-gear inventory. Knowing you have the part is half of quoting a repair. Consumables get stock counts; durable test gear gets tracked as it's assigned out and returned. A tablet-friendly app plus a REST API that benchhud reads, so stock shows up on the HUD.

**[benchhud-intake](https://github.com/IamMrCupp/benchhud-intake)** — the front door for incoming jobs. It's a separate service for one reason: anything benchhud can see might end up on a stream, so customer data lives nowhere near it.

**[bench-recon](https://github.com/IamMrCupp/bench-recon)** — the system of record for hardware, automotive, and IoT pentest engagements: scope, authorization, targets, an append-only findings log, firmware dumps. FastAPI + SQLite, self-hosted, LAN-only. The code is public; the engagement data stays on the bench. benchhud only ever gets a ref-safe projection, so nothing identifying ends up on stream.

**[bench-suite](https://github.com/IamMrCupp/bench-suite)** — one install for the whole bench. A signed apt repo for Ubuntu, a [Homebrew tap](https://github.com/IamMrCupp/homebrew-bench) for the Mac, and `bench-setup`, which wires the apps to each other — one password, API tokens minted and dropped into benchhud's config — so a fresh box goes from nothing to a working bench without copying URLs between configs.

**[burnwright](https://github.com/IamMrCupp/burnwright)** — an open-source, cross-platform GUI for XGecu/MiniPRO chip programmers (T48, T56, T76, TL866). Rust + Tauri on top of minipro, so there's no closed-source vendor app in the loop. GPLv3. Open-source laptop EC flashing is [on the roadmap](https://github.com/IamMrCupp/burnwright/issues/36).

**[pcie-gpu-test-rig](https://github.com/IamMrCupp/pcie-gpu-test-rig)** — power a graphics card with no motherboard. A fused, switched, metered 12 V box between a current-limited bench supply and a PCIe riser. Put a dead card on it and in thirty seconds you know whether it draws nothing, idles, or drags the supply into current limit. KiCad schematic + build guide, MIT.

**[OpenBoardView](https://mrcupp.com/page/openboardview/)** — not mine, but I keep patching it. Cross-probing — click a part on the board, the schematic PDF jumps to it — never worked on macOS; a PDF bridge fixes that. Since then: opening KiCad and legacy `.bv` boards directly, and four parser fixes for GenCAD, ASC, XZZ, and CAD files. All [sent upstream](https://github.com/OpenBoardView/OpenBoardView/pulls?q=is%3Apr+author%3AIamMrCupp).

**[bench-stream](https://github.com/IamMrCupp/bench-stream)** — the small stuff that keeps the bench's stream running. Go-live helpers, a scene switcher that follows the scope arm and the app in focus, mic recovery for when the wireless receiver drops off USB, a Mevo SRT relay that strips the audio track the camera won't stop sending, and udev rules that put the cameras back the way they were after a replug. It all used to live only on the bench; now the bench installs it from here. AGPL-3.0.

The bench streams live on [Twitch](https://www.twitch.tv/iammrcupp) and [YouTube](https://www.youtube.com/@IamMrCupp), on Castwright — see below.

### 📡 streaming

**[Castwright](https://github.com/castwright)** — live streaming and production built around one rule: the stream stays up. It started as "OBS crashed mid-set again" and turned into an actual project. Every source — cameras, SRT and RTSP feeds, browser overlays, plugins — runs as its own supervised process, so when one dies it shows as offline instead of taking the program down. Encode once, fan out to Twitch, YouTube and a recording, each with its own buffer and reconnects. A headless Rust engine on GStreamer and wgpu, sized for a 4 GB integrated GPU; obs-websocket compatible so Stream Deck setups keep working, and it imports OBS scene collections. Head to head with OBS on the same bench, it matched OBS on CPU and used about 90 MiB less VRAM. Pre-1.0, and it runs the bench stream today.

- **[castwright](https://github.com/castwright/castwright)** — the engine, plus a Stream Deck plugin and a small webhook relay for Ko-fi, Buy Me a Coffee and Patreon alerts. AGPL-3.0; the plugin API is MIT/Apache-2.0, so plugins can be under any licence.
- **[booth](https://github.com/castwright/booth)** — the desktop app you run the show from. Qt (PySide6), and it talks to the engine over the same API as everything else, so nothing is booth-only. AGPL-3.0.
- **[duplexchat](https://github.com/castwright/duplexchat)** — stream chat that goes both ways: Twitch and YouTube in one feed, on an overlay and a dock you can reply from, plus one form that sets the title and category on both. A Go port of my [multichat](https://github.com/IamMrCupp/megarohas_multichat) fork of [megarohas's overlay](https://github.com/megarohas/megarohas_multichat), as one small executable with nothing to install. Runs with OBS or as a Castwright plugin. MIT.
- **[announcer](https://github.com/castwright/announcer)** — one "I'm live" post to Discord, Bluesky, Threads, Facebook, Instagram, Twitch and YouTube chat at once, with a preview per platform and a retry for any post that didn't land. Go, MIT.

### 🖨️ printing & making

**[3d-printer-models](https://github.com/IamMrCupp/3d-printer-models)** — thirty-eight printable models, kept as parametric OpenSCAD source so you can regenerate them, not just download a fixed STL. Each one ships its own versioned release — and they're on [Thingiverse](https://www.thingiverse.com/IamMrCupp/designs) too, if you'd rather grab an STL than run OpenSCAD. Most of them hold the bench together: hot-air nozzle holders, soldering station mounts, a BGA rack, a thermal-cam mount, a heat-gun holder, spools for solder and wick. Models are CC BY-NC (one remix is BY-NC-SA); the library and tooling are MIT, so you can build on them.

**[clickfinity-openscad](https://github.com/IamMrCupp/clickfinity-openscad)** — magnet-free Gridfinity baseplates. Flexible latch tongues catch a standard bin foot instead of magnets, plates join edge-to-edge with underside bowtie keys, and the whole thing is parametric — one command gets you any grid size. It clicks, and it tiles. Every release ships ready-to-print STLs.

**Snapmaker U1 tooling** — [firmware helper scripts](https://github.com/IamMrCupp/SnapmakerU1-Firmware-Helper-Scripts) for patching custom filament profiles into the U1's GUI binary and debugging RFID spool detection when it starts lying to you, plus an [iOS app](https://github.com/IamMrCupp/OpenSpool-Filament-NFC-Tag-Generator-iOS-App) that writes OpenSpool NFC tags with the full field set the U1 understands.

### 🛠️ tools & apps

**[claude-project-kit](https://github.com/IamMrCupp/claude-project-kit)** — scaffolding that starts every AI-assisted session already grounded. A bootstrap script, lifecycle commands for starting and ending sessions, and a lint that catches convention drift. The templates aren't the point — what they do *to* the assistant is. Open source. Use it.

**[apptracker](https://github.com/IamMrCupp/apptracker)** — a self-hosted job application and networking tracker. Most of them trap your data in one browser on one machine; this one is a single static Go binary with the web UI baked in and pure-Go SQLite behind it, so it runs in your own cluster and follows you across devices.

**[recipe-card-maker](https://github.com/IamMrCupp/recipe-card-maker)** — recipes in by hand or imported from a website, a photo, or a pasted social post; full-page binder PDFs and 4×6 recipe-tin cards out. Containerized, because apparently that's how I make cookies now.

**[mrcupp-project](https://github.com/IamMrCupp/mrcupp-project)** — the Hugo source behind [mrcupp.com](https://mrcupp.com), where every project above has a longer write-up.

### 💬 chat & bots

**[annoybots](https://github.com/IamMrCupp/annoybots)** — the eggdrop and BMotion era, rebuilt as one Go binary. IRC, Twitch, and Discord all at once, a shared Redis bus so the bots behave like an actual botnet, a Markov brain that still babbles, a cross-platform partyline, and eggdrop-style channel keeping. Distroless image, GitOps-deployed to Kubernetes, because of course it is.

**[pwnagotchi-plugins](https://github.com/IamMrCupp/pwnagotchi-plugins)** — two small plugins for the little Wi-Fi-handshake Tamagotchi: an age readout the current image lost, and a pcap cleaner.

### 🔜 coming up

**[sekrit](https://mrcupp.com/page/sekrit/)** — open, self-hostable event ticketing for independent promoters. No gatekeeping, you own your attendee list, and your money never touches the platform. Pre-alpha and private for now, open source once it's ready — and the first thing here built for the scene rather than the bench.

---

## day job stuff

30+ years in computers and electronics. Senior Infrastructure Engineer doing the full stack of SRE/DevOps work: Terraform/IaC, Linux administration, Python/Go/Rust development, heavy multi-cloud across AWS, GCP, and Azure, Kubernetes (cloud and bare metal), networking, and yes — on-call. I care a lot about reliability, observability, and not being paged at 3am.

Tech I live in: `Terraform` `AWS` `GCP` `Azure` `Kubernetes` `Linux` `Python` `Go` `Rust` `Networking`

---

## also me

- 🎛️ Performing DJ — Autonomic, Halftime DnB, Grey Area. Regular on EMP Radio's Demo Derby and Slappy Hour  
- 🎨 VJ — GLSL/ISF shaders in Synesthesia  
- 📻 Internet radio — [Tech-Noid.net](https://tech-noid.net)  
- 🍵 Gongfu tea nerd (Jesse's Tea Club)  
- 🐱 Cat dad  
- 🔫 New to shooting, learning fast  

---

## find me

[mrcupp.com](https://mrcupp.com) · [yolorepair.com](https://yolorepair.com) · [resume](https://mrcupp.com/page/resume/) · [linkedin.com/in/mrcupp](https://linkedin.com/in/mrcupp) · [twitch.tv/iammrcupp](https://www.twitch.tv/iammrcupp) · [youtube.com/@IamMrCupp](https://www.youtube.com/@IamMrCupp) · [linktr.ee/IamMrCupp](https://linktr.ee/IamMrCupp)

[![Patreon](https://img.shields.io/badge/Patreon-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://www.patreon.com/cw/IamMrCupp) [![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/IamMrCupp) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/IamMrCupp)
