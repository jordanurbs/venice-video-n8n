# Venice API Video Generation Workflows

> **Want AI that actually runs your workflows while you sleep?** Learn n8n automation with AI agents that trigger, execute, and iterate on their own: [skool.com/aicaptains](https://skool.com/aicaptains)

---

An n8n workflow file containing **two separate workflows** for generating AI videos using the Venice AI API:

1. **Text-to-Video** — Generate a video directly from a text prompt
2. **Image-to-Video** — Generate an AI image first, then animate it into a video

## Prerequisites

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Venice AI API key ([Get one here](https://venice.ai))

## Installation

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `Venice_API_Image-to-Video_Generation.json`
4. The workflow canvas will show both workflows side by side

## ⚠️ Important: How to Use

This file contains **two independent workflows**. There is a single **Manual Trigger** node that you must connect to the workflow you want to run.

### To run a workflow:

1. **Drag the Manual Trigger** node to connect it to the **Set Parameters** node of your chosen workflow
2. **Configure the Set Parameters** node with your API key and prompts
3. Click **Execute Workflow**

The workflows are visually separated on the canvas with sticky notes:
- 🟨 **Text-to-Video** (top section)
- 🟪 **Image-to-Video** (bottom section)

---

## Workflow 1: Text-to-Video

Generates a video directly from a text prompt using Venice's text-to-video models.

### Configuration (Set Parameters node)

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `api_key` | `YOUR_VENICE_API_KEY` | Your Venice AI API key |
| `prompt` | Cyberpunk city at night... | Text description of the video |
| `model` | `wan-2.5-preview-text-to-video` | Video generation model |
| `duration` | `5s` | Video duration |

### Flow

```
Manual Trigger → Set Parameters → Queue Video Job → Extract Queue Info
                                                          ↓
Success ← Cleanup ← Download Video ←── Video Ready? ←── Check Video Status
                                              ↓                ↑
                                       Update Poll Count ──→ Max Polls?
                                                              ↓
                                                        Timeout Error
```

---

## Workflow 2: Image-to-Video

First generates an AI image from a text prompt, then animates that image into a video.

### Configuration (Set Parameters1 node)

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `api_key` | `YOUR_VENICE_API_KEY` | Your Venice AI API key |
| `image_prompt` | Dragon on mountain peak... | Text prompt for image generation |
| `video_prompt` | Dragon spreads wings... | Text prompt for video motion |
| `image_model` | `qwen-image` | Model for image generation |
| `video_model` | `kling-2.6-pro-image-to-video` | Model for video generation |
| `duration` | `5s` | Video duration |
| `image_size` | `1024x1024` | Generated image dimensions |

### Flow

```
Manual Trigger → Set Parameters1 → Generate Image → Extract Image URL
                                                          ↓
                                                   Queue Video Job1
                                                          ↓
                                                   Extract Queue Info1
                                                          ↓
Success1 ← Cleanup1 ← Download Video1 ←── Video Ready?1 ←── Check Video Status1
                                               ↓                  ↑
                                        Update Poll Count1 ──→ Max Polls?1
                                                                  ↓
                                                            Timeout Error1
```

---

## API Endpoints Used

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/images/generations` | POST | Generate image from text (Image-to-Video only) |
| `/api/v1/video/queue` | POST | Queue video generation job |
| `/api/v1/video/retrieve` | POST | Check status / download video |
| `/api/v1/video/complete` | POST | Mark job as complete |

## Polling & Timeout

Both workflows use the same polling mechanism:
- Polls every **10 seconds**
- Maximum **60 attempts** (10-minute timeout)
- If the video isn't ready after 60 polls, the workflow outputs a timeout error

## Output

### On Success

**Text-to-Video:**
```json
{
  "result": "Video generated and downloaded successfully!",
  "queue_id": "<job-id>",
  "data": "<video-binary>"
}
```

**Image-to-Video:**
```json
{
  "result": "Image-to-Video generated successfully!",
  "queue_id": "<job-id>",
  "source_image": "<generated-image-url>",
  "data": "<video-binary>"
}
```

### On Timeout
```json
{
  "error": "Timeout: Video generation exceeded maximum poll attempts (10 minutes)",
  "queue_id": "<job-id>"
}
```

## Customization Ideas

- **Change the trigger**: Replace Manual Trigger with Webhook, Schedule, or other triggers
- **Add storage**: Connect Success nodes to Google Drive, S3, or local file storage
- **Send notifications**: Add Slack, Email, or Discord nodes after Success/Timeout
- **Chain workflows**: Use the Image-to-Video output image URL as input for multiple video variations

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Workflow doesn't run | Make sure Manual Trigger is connected to your chosen Set Parameters node |
| Authentication error | Verify your API key in the Set Parameters node |
| Image generation fails | Check if your prompt violates content policies |
| Video stuck in progress | Video generation can take several minutes; this is normal |
| Timeout errors | Try simpler prompts or increase the max poll count (default: 60) |

## Links

- [Venice AI](https://venice.ai)
- [Venice API Documentation](https://docs.venice.ai)
- [n8n Documentation](https://docs.n8n.io)

---

> **Want AI that actually runs your workflows while you sleep?** Learn n8n automation with AI agents that trigger, execute, and iterate on their own: [skool.com/aicaptains](https://skool.com/aicaptains)
