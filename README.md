# Igor Paunovic · sky-rk3588

Three months ago I was learning what `git commit` does. Then my Orange Pi 5
Plus and I got carried away.

I work on making **Rockchip RK3588** a first-class citizen on mainline
Linux — HDR video, hardware decoding, HDMI capture — and I write down
everything I learn so the next person has an easier climb.

## Things I've built and sent upstream

🎬 **[Chromium NV15 patches](https://github.com/sky-rk3588/rk3588-chromium-nv15)** —
YouTube 4K60 VP9 HDR with hardware decoding on RK3588
([CL 8094022](https://chromium-review.googlesource.com/c/chromium/src/+/8094022))

🖥️ **HDMI Colorspace kernel patch** — enables the KWin HDR toggle on RK3588
([on dri-devel](https://lore.kernel.org/dri-devel/20260714202850.40999-1-royalnet026@gmail.com/))

🔊 **[HDMI-input audio capture driver](https://github.com/sky-rk3588/rk3588-hdmirx-audio)** —
audio support for the mainline Synopsys HDMI RX driver
([PATCH v2 on linux-media](https://lore.kernel.org/linux-media/20260715200834.8486-1-royalnet026@gmail.com/))

🛠️ **rkvdec fixes in the Beryllium kernel** — VP9 Profile 2 (10-bit) decode
enablement and a stride fix for portrait video
([PR #8](https://github.com/beryllium-org/linux-beryllium/pull/8))

📖 **[Kako poslati patch u Linux kernel](https://github.com/sky-rk3588/rk3588-hdmirx-audio/blob/main/docs/kako-poslati-kernel-patch.md)** —
a Serbian-language, plain-words guide to sending your first kernel patch

## How I work

Step by step, with notes. Every project here was built by reading logs,
asking questions, keeping backups, and celebrating small wins. If I can do
it, so can you — that's the whole point of writing it down.

## Team: Igor & Claude 🤝

I build all of this side by side with **Claude** (Anthropic's AI) — we
debug together, read logs together, and learn together. Every command
runs through my hands, every patch is tested on my hardware and signed
with my name — but the map we follow is drawn by two. Honest credit
where it's due, same as `Assisted-by:` in a kernel patch.

📫 royalnet026@gmail.com
