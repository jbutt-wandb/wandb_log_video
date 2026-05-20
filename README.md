# wandb_log_video

Log local media files to Weights & Biases so they appear in the W&B UI with a per-step slider.

The notebook in this repo (`log_videos_to_wandb.ipynb`) demonstrates the pattern on a small set of mp4 rollouts captured at different training steps across two training runs. The same approach works for images, audio, html, or any other `wandb.*` media type — the trick is to log to the **same media key** across multiple `step=` values within a single W&B run, which is what tells the W&B media panel to render a step scrubber.

The associated W&B project for this repo: <https://wandb.ai/wandb-smle/jb_media_logging?nw=qmwzqqmw5xb>

## What's in here

```
.
├── log_videos_to_wandb.ipynb   # the notebook
├── videos/                     # source mp4s, named step<N>_run<M>.mp4
├── pyproject.toml              # uv-managed Python project
├── .env_example                # template for required env vars
└── .env                        # your local copy (gitignored)
```

The `videos/` directory holds six mp4s — two training runs (`run1`, `run2`), three steps each (`step0`, `step1`, `step2`).

## Setup

1. Install dependencies (uv):

   ```bash
   uv sync
   ```

2. Copy `.env_example` to `.env` and fill in your W&B credentials:

   ```bash
   cp .env_example .env
   ```

   ```
   WANDB_API_KEY=...
   WANDB_ENTITY=your-entity
   WANDB_PROJECT=your-project
   ```

## Run

Open `log_videos_to_wandb.ipynb` in Jupyter / VS Code and run all cells. Two W&B runs are created in your project (`jb_vid_1` and `jb_vid_2`); each one has a `videos` media panel with a step slider you can drag from step 0 to step 2.

## Key idea: how the step slider works

Inside a single W&B run, log the same media key at successive `step` values:

```python
with wandb.init(entity=..., project=..., name="jb_vid_1") as run:
    for step in range(3):
        run.log({"videos": wandb.Video(f"videos/step{step}_run1.mp4")}, step=step)
```

Because every log uses the key `"videos"`, W&B groups them into one media panel. Because each log has a distinct `step=`, the panel renders a slider over those steps. Open the run in the UI and drag the slider to scrub through the rollouts.

The same trick works for `wandb.Image`, `wandb.Audio`, `wandb.Html`, etc. — log the same key at multiple steps and the UI gives you a scrubber for free.
