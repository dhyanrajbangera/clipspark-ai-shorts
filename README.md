# ClipSpark

A browser-based AI Shorts editor for video files you own or have permission to edit.

## Use it

Open the hosted ClipSpark site, choose a local video, select a target clip length, and choose **Find clips with AI**. Whisper tiny runs in your browser and creates timestamped clip suggestions. Choose English, Hindi, or automatic multilingual detection; captions stay in the spoken language. Select Base for better accuracy or Tiny for a faster scan. Audio chunks overlap to preserve words near their boundaries. Select a clip to preview its vertical crop and moving captions, choose a caption highlight color, then export a WebM Short.

The model is downloaded from Hugging Face on first use and cached by the browser. Video and audio are processed on-device; the source file is not uploaded. YouTube URLs are available for preview only because the embedded player does not expose the underlying video file for editing.

## Current limits

- Clip finding uses AI speech recognition plus transcript cues to rank likely hooks; review the suggested moments before sharing.
- English and multilingual Base/Tiny Whisper models are available. Base generally recognizes speech more accurately but downloads a larger model; Tiny is faster. Hindi and automatic detection use multilingual Whisper. Automatic detection supports many languages and can be less accurate than selecting the spoken language.
- Export is WebM from the browser's canvas recorder, not MP4. Chrome or Edge is recommended; some browsers do not support canvas video recording.
- Very long or high-resolution videos may use a lot of device memory. The analysis covers up to the first 15 minutes.
