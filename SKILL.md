---
name: edit-decision-map
description: "Build a source-timed edit decision list for local footage before cutting it."
---

# Edit Decision Map

Probe each source for duration, frame rate mode, rotation, audio streams and start time. Use a stable clip ID and choose seconds or timecode with an explicit frame rate.

For every edit record source in/out, timeline in/out, what changes, and a reason. Mark meaningful ambience, reaction handles and intentionally silent beats. If a user gives only notes, return the map and label unverified timestamps.

Use stream copying for simple rough assembly only when keyframe accuracy is acceptable. For frame-accurate delivery use decoded cuts and preserve spatial framing and audio sync. Write outputs outside source folders.

Deliver the edit table with a short review list. Example: `A02 00:12.40–00:16.85 → 00:03.00–00:07.45 | hold on the reaction through the end of the sentence`.

## Media Variant Factory

Read the master properties and ask for a target profile only when required specs are absent and consequential. Build the rendition matrix with canvas, crop/pad choice, rate mode, codec, audio, subtitle mode and filename. Treat HDR conversion as a color decision with an explicit target.

Generate one short preview around a demanding moment such as fast movement, dark gradients or caption changes. For repeated conversions, normalize the input properties before joining segments. Use per-format framing cues and keep captions within the requested safe area.

If producing files, probe each result for dimensions, duration and streams. Report requested versus observed values and identify any unbuilt variant.

Example: if a wide product demo has labels at both edges, create a vertical layout with an intentional inset instead of center-cropping the labels.

For an extended checklist, use [Video Delivery Qc](video-delivery-qc.md) when that step is part of the brief.
