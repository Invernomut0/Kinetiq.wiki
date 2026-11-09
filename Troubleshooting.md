# Troubleshooting

**macOS says it cannot verify the developer.** Kinetiq is not notarized. Use **System Settings → Privacy & Security → Open Anyway**. See [[Installation]].

**Windows move but do not wobble, or close with no effect.** Screen Recording is missing. Grant it in **System Settings → Privacy & Security → Screen Recording**, then quit and reopen Kinetiq.

**Nothing happens when I drag.** Check **Accessibility** for Kinetiq, that **Kinetiq Enabled** is ticked in the menu, and that the app is not in [[Rules and Exclusions]]. The **Overview** and **Diagnostics** pages show engine and permission status.

**I rebuilt or updated the app and permissions stopped working.** macOS ties permissions to the app's signature. Remove Kinetiq from both lists in Privacy & Security and add it again.

**⌘M does not play my minimize effect.** By design: only the yellow button plays it; ⌘M and the Dock keep the system animation.

**⌃⌥↑ does nothing.** Turn on the shortcut on the **Layouts** page; another app may be using the same combination.

**An effect is refused or looks simpler.** Check **Performance**: Low quality reduces detail, and critical thermal pressure pauses GPU-heavy effects until the Mac cools down.

**How do I reset everything?** **Settings → Reset Effect Settings…** restores effects, physics, rules and the screen saver. Your enable state and drag shortcut are kept.

Still stuck? [Open an issue](https://github.com/Invernomut0/Kinetiq/issues).
