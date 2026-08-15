# Clip Reel Pro — Railway Deployment

This package is prepared for Railway using Docker.

## Deploy
1. Upload the contents of this folder to the root of the GitHub repository.
2. Make sure `Dockerfile`, `railway.toml`, `requirements.txt`, `Procfile`, `app_privacy.py`, and `clipper_v2.py` are in the repository root.
3. In Railway, deploy the GitHub repository.
4. Railway will build the Docker image and install FFmpeg automatically.
5. Open the generated Railway domain.

## Important
- Railway needs a public domain for browser access.
- Generated clips are kept temporarily and cleaned up automatically.
- Video processing is CPU/RAM intensive; the smallest Railway plan may be slow or run out of memory on large videos.

## Full Video Download
The UI now includes a Full Video tab. It uses yt-dlp for public/permitted URLs supported by yt-dlp and returns the completed MP4 as a browser attachment. Files remain temporary and are removed by the cleanup worker.
