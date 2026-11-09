# Performance and Quality

Choose **Auto**, **Low**, **Balanced**, **High** or **Ultra** in the menu bar (**Render Quality**) or on the **Performance** page. These are resource ceilings, not promised frame rates.

| Quality | Texture scale | Particles | Mesh per axis | Secondary rate |
|---|---:|---:|---:|---:|
| Low | 0.5× | 400 | 16 | 30 Hz |
| Balanced | 0.75× | 1000 | 32 | 60 Hz |
| High (Auto start) | 1.0× | 1500 | 48 | 90 Hz |
| Ultra | 1.0× | 1500 | 64 | 120 Hz |

**Auto** starts at High and steps down one resource at a time when real GPU timings stay high, then recovers when they drop. Effects stay available at every step.

Low Power Mode or fair thermal pressure caps quality at Balanced, serious pressure at Low. Only **critical** thermal pressure pauses GPU-heavy effects until the Mac cools down.

The Performance page shows the resolved quality, the reason and the last measured GPU time.
