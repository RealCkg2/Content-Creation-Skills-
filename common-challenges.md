# Common Challenges & Fixes

## Known AI Video Failure Modes

| Challenge | Why It Happens | The Fix |
|-----------|----------------|---------|
| **Face distortion** | Too many elements competing for AI attention | One face visible per scene only |
| **Melting hands** | Complex joint prediction failure | Avoid close-ups on hands; keep hands out of frame |
| **Unnatural walking** | Gait physics are difficult to maintain | Use tracking shots, not full body standing/walking |
| **Objects randomly appearing** | AI hallucinates scene elements when vague | Be very specific about exactly what IS in the scene |
| **Flickering / inconsistency** | Frame-to-frame consistency drops | Add: "smooth motion, consistent lighting" |
| **Weak / generic result** | Prompt lacks specificity | Use the universal fix below |
| **Incorrect mood** | No mood or style specified | Always name a color grade and visual style |
| **Subject changes mid-clip** | Subject description is vague | Be ultra-specific: describe clothing, hair, skin tone, age |
| **Background chaos** | Too many scene elements | Describe the background explicitly and simply |
| **Camera drift when static intended** | No explicit instruction | Add: "camera completely still, no movement" |

---

## Universal Fix — Append to Any Weak Prompt

When results are poor, add this to the end of your prompt:

> *"cinematic, slow motion, shallow depth of field, warm golden light"*

---

## Tips by Situation

### When generating people:
- One face per scene
- Describe clothing explicitly
- Avoid full-body walking shots — use tracking instead
- Never ask for hand close-ups

### When generating products:
- Image-to-video is always better than text-to-video for products
- Use dolly in for the main reveal
- Specify surface/environment explicitly
- Add "particles" or "lens flare" for premium feel

### When generating locations:
- Aerial/drone = best for establishing location
- Pan shots = good for interiors
- Steadicam = best for following through a space

### When the AI adds unwanted elements:
Add to prompt: *"nothing else in the frame, clean composition, minimal background"*

### When you want more cinematic quality:
Add: *"anamorphic lens, 24fps cinematic, teal and orange color grade, shallow depth of field"*

---

## Tool Recommendation Guide

| Tool | Best For | Tier |
|------|----------|------|
| **Grok** | Quick generation, beginners, free tier available | Beginner |
| **Runway** | Style transfer, video-to-video, advanced | Advanced |
| **Kling** | Consistent subjects, product shots | Intermediate |
| **Veo (Google)** | High quality, image-to-video, portrait shots | Intermediate-Advanced |
| **Sora** | Complex scenes, long clips | Advanced |

### How to Use Grok (6 Steps)
1. Go to grok.com — sign in free with Google or X
2. Select "Generate Video" in the interface
3. Upload your image (JPG or PNG, clear quality preferred)
4. Paste your prompt into the text box
5. Hit Generate — wait 30–90 seconds, do not close the tab
6. Click Download and save your .mp4 file

---

## Credit Conservation Tips

- Plan your full prompt BEFORE generating — don't waste credits on weak prompts
- Test with text-to-video first, then refine with image-to-video
- Generate the image prompt first and get the image right before animating
- Save your best prompts — build a personal library
