# ClipSpark

A browser-based AI Shorts editor for video files you own or have permission to edit.

## Use it

Open the hosted ClipSpark site, choose a local video, select a target clip length, and choose **Find clips with AI**. The English Whisper tiny speech model runs in your browser and creates timestamped clip suggestions. Select a clip to preview its vertical crop, choose a caption color and effect, then export a branded Short.

The editor includes word pop, neon glow, caption box, and clean outline styles. Every video export includes a ClipSpark AI watermark at the bottom. Export WebM or MP4 when your browser supports it, choose 540p or 720p, and download SRT captions or a plain transcript.

The model is downloaded from Hugging Face on first use and cached by the browser. Video and audio are processed on-device; the source file is not uploaded. YouTube URLs are available for preview only because the embedded player does not expose the underlying video file for editing.

## Current limits

- Clip finding uses AI speech recognition plus transcript cues to rank likely hooks; review the suggested moments before sharing.
- English speech is supported by the bundled Whisper tiny English model.
- Video export formats depend on browser support. Chrome or Edge is recommended.
- Very long or high-resolution videos may use a lot of device memory. The analysis covers up to the first 15 minutes.
