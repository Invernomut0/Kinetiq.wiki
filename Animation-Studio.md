# Animation Studio

Build your own window effect by stacking layers on a timeline, then use it when a window opens, closes or is minimized.

![Animation Studio](https://raw.githubusercontent.com/Invernomut0/Kinetiq/main/marketing/Kinetiq-animation-studio-1920x1080.png)

## Make an effect in three steps

1. **Add Layer.** Choose a *Studio effect* (19, with editable parameters) or a *Built-in effect*: any of the 30 close shaders, 6 entrances or 9 Dock morphs. New layers start where the last one ends; change **Starts at** to overlap them. Overlapping layers chain: each one transforms the previous one's result, so a Ripple can feed Incinerate.
2. **Edit.** Name, enabled, **Play in reverse** (a close shader becomes an entrance, a Dock morph a restore), start, duration and speed curve. Studio layers also have variants and parameters; **Keyframes** animates one parameter over the layer's time.
3. **Save and use.** **Save** (⌘S) adds it to **My Effects**. **Use when… → When a window closes** (or opens, or minimize) makes it play automatically. The status line confirms where it is used.

Try **Load an Example** for a Studio Ripple followed by the built-in Incinerate.

## Tips

- The preview loops with its own Play button and follows every edit. Click the timeline ruler to move the playhead.
- For **Close** and **Minimize**, end with a layer that makes the window disappear: the effect plays on the window's last image after it is gone.
- **Run on Window** plays the composition once on a real window and puts it back.
- **My Effects** in the toolbar opens, creates and deletes saved effects. They also appear in the Effects library and the menu bar.
- Magnet, Gravity, Cube, Orbit and Exposé 3D run on the desktop only as a single layer. Liquid and Window Destruction are not layers.

Documents export as JSON (schema 2). Full reference: [docs/animation-studio.md](https://github.com/Invernomut0/Kinetiq/blob/main/docs/animation-studio.md).
