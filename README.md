# ai-content-forge 🔨

Batch AI asset creation pipeline for video & image content.

## structure

```
ai-content-forge/
├── projects/                    # individual campaign projects
│   └── displate-burger-parody/  # Displate CEO magnet burger parody video
├── assets/
│   ├── reference-images/        # CEO photos, brand assets, style refs
│   └── prop-designs/            # AI-generated prop concept images
├── templates/
│   ├── video-prompts/           # reusable video generation prompt templates
│   ├── image-prompts/           # reusable image generation prompt templates
│   └── storyboards/             # storyboard markdown templates
└── docs/                        # guides, tool notes, workflows
```

## projects

| project | status | platform | description |
|---------|--------|----------|-------------|
| displate-burger-parody | 🟡 in progress | Kling / Higgsfield | Parody of McDonald's CEO taste test — Displate CEO eats a magnet burger |

## tools in use

- **Kling** — video generation (character consistency via reference image)
- **Higgsfield** — video generation (motion + style)
- **Midjourney / Flux** — prop & scene image generation
- **RunwayML** — video editing / inpainting
