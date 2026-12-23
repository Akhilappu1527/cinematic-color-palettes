# Using poster-check with this repo

This repo genuinely depends on
[cinematic-poster-checker](https://pypi.org/project/cinematic-poster-checker/)
(the `poster-check` CLI) to verify finished exports against quality gates
(resolution, fps, duration, audio, loudness, near-still ratio).

## Install

```bash
pip install -r requirements.txt
```

`requirements.txt` installs
[`cinematic-poster-checker>=0.1.0`](https://pypi.org/project/cinematic-poster-checker/)
from PyPI.

## Check an export

```bash
poster-check export.mp4 --loudness --motion
# or via the wrapper in this repo:
python tools/check_export.py export.mp4 --loudness --motion
```

Requires `ffmpeg`/`ffprobe` on PATH. Exit code 0 means every gate passed.
