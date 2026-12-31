# Omarchy theme loops

The live background loops for the built-in Omarchy themes: a quiet version of a theme's still that keeps moving, which OWE plays in the still's place while animations are on. They ship as the `omarchy-themes-loops` package, which installs `<theme>/<name>.mp4` here to `/usr/share/omarchy/themes/<theme>/backgrounds/loops/<name>.mp4`.

A loop plays in place of the still with the same name in that theme in [omacom/omarchy-themes-backgrounds](https://github.com/omacom/omarchy-themes-backgrounds), so `lumon/01-united-in-severance.mp4` belongs to `lumon/01-united-in-severance.webp` there. Its first frame is that still and its last frame leads straight back into it. See `docs/theming.md` in [omacom/omarchy](https://github.com/omacom/omarchy) for how loops play.

To add a panorama, keep the original loop and place `<name>@32x9.mp4` beside it in the same theme. OWE uses the companion on matching wide screens and the original everywhere else, including when the companion is missing. Both clips need the original still. The backgrounds package can release its `<name>@32x9.svg` independently.

Run `bin/check ../omarchy-themes-backgrounds` with FFmpeg installed. Every loop must be H.264 with no B-frames, one keyframe, colour tags and a duration of twenty seconds or less. The original must match its still's shape and be no larger. The companion must be 32:9 with square pixels, at most 5120×1440, with no audio track and the same duration, frame count and cadence as the original.

To add or change a loop, open a pull request here. Once it merges, cut a release tagged with the date, `vYYYY.MM.DD` (or `vYYYY.MM.DD.1` for a second one that day). [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs) picks the release up and updates `omarchy-themes-loops` to it.
