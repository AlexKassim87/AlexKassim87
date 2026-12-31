![Alex Kassim — Developer working with web video and WebAssembly](header.svg)

I’m interested in what a browser can do with a video file before it ever reaches a server. My current project lets people trim, encode and check a clip directly on their device.

## Status Studio

**[Try the live app](https://alexkassim87.github.io/status-studio/)** &nbsp; · &nbsp; [Browse the source](https://github.com/AlexKassim87/status-studio) &nbsp; · &nbsp; [Read the Go verifier](https://github.com/AlexKassim87/status-studio/blob/main/verify.go)

A video preparation tool for WhatsApp Status. Select a 30-second clip, fit or crop it to a vertical frame, then export an MP4. The original file stays on your device.

### How I check the export

Choosing 60 FPS in a menu tells you what you requested. To see what the encoder actually produced, I built a small MP4 reader in **Go** and compiled it to **WebAssembly**. It reads the dimensions and timing tables from the finished file and compares them with the requested settings.

I checked the results against FFprobe using two one-second test exports.

| Local export | Frames | Average frame rate |
| --- | ---: | ---: |
| 720 × 1280 | 30 | 30 FPS |
| 1080 × 1920 | 60 | 60 FPS |

These checks cover the downloaded MP4. WhatsApp can re-encode the video after upload.

**Built with** &nbsp; JavaScript · WebCodecs · Mediabunny · Go · WebAssembly
