---
name: character-turnaround-generator
description: Generate professional character reference sheets from uploaded reference images using image-to-image (img2img) transformation, or from a detailed text description using text-to-image (txt2img) for the preview followed by img2img for all outputs. Use this skill when the user uploads a photo of a person or character and wants a complete reference set, or when the user provides a detailed text description of a character and wants the same comprehensive output. Supports both image-based and text-based character creation paths.
---

# Character Turnaround Generator

Generate comprehensive character reference sheets using **image-to-image (img2img)** or **text-to-image (txt2img)** generation. The skill supports two entry paths:
- **Image-to-Image path**: User uploads a reference photo; all outputs are derived from that photo via img2img transformation.
- **Text-to-Image path**: User provides no photo; the preview is generated from a text description (txt2img), then all subsequent outputs use the approved preview as the img2img source anchor.

## Input Requirement

This skill accepts **one of two inputs**:

1. **Reference image(s)** (preferred) — The user uploads at least one photo of the character. All outputs are derived from this photo via img2img.
2. **Text description only** — If the user has no reference image, they may provide a detailed text description of the character's appearance, clothing, pose, and style. The skill will first generate a preview from text (txt2img), then use that preview as the anchor for all subsequent img2img transformations.

**If the user has neither uploaded an image nor provided a text description**, ask them to do one or the other before proceeding.

## How This Skill Works

### Image-to-Image (img2img) Path

When the user provides a reference photo:
- Every output image starts from the user's reference photo as the source
- The AI modifies the source image based on prompt instructions (change pose, change expression, change angle)
- The closer the desired output is to the source, the more faithfully the face/body/features are preserved
- Large transformations (full profile side view, extreme emotion) naturally cause more drift from the original

### Text-to-Image (txt2img) + Image-to-Image Path

When the user provides no reference photo:
1. First, generate a front-facing preview from the user's text description using **txt2img**
2. Present multiple preview candidates for user selection: 3×2 for img2img, 5×2 for txt2img
3. After the user approves one candidate, upscale it to `archive/00_preview_front.png`
4. All subsequent images (turnaround, expressions, head turns, etc.) use the **approved preview** as the img2img source anchor
5. This anchors the face, clothing, and proportions to the preview, keeping consistency across the full set

**Key difference:**
- Text-to-image = AI imagines a face from a description (face is created once, then anchored)
- Image-to-image = AI modifies an existing face (face stays anchored to the reference)

## Workflow Overview

**Image-to-Image path:** User provides a reference photo → generate preview candidates via img2img → user selects one → generate full set via img2img from the original reference.

**Text-to-Image path:** User provides no photo, only a text description → generate preview candidates via txt2img → user selects one → generate full set via img2img from the approved preview.

**Output (both paths):** 6 images (1 preview + 5 final: 3 turnaround views + 1 expression grid + 1 head turn grid) + ROLE.md + AGENTS.md.

## Workflow

### 0. Collect Character Name & Auto-Detect Clothing Features

Before any image generation or folder creation, confirm two required inputs:

#### A. Character Name (User Input)

Prompt the user for the exact character name:

```
Please enter the character name (no spaces, no special characters, no emoji):
```

**Validation rules:**
- No spaces, no tabs
- No special ASCII characters (e.g., `!@#$%^&*()-+=[]{}|\:;"'<>,.?/`)
- No emoji or non-text Unicode symbols
- Allowed characters: letters (any language), numbers, underscores `_`, CJK characters
- Case-sensitive — preserve exactly as typed
- If invalid, reject and ask again with: `Invalid character name. No spaces, no special characters, no emoji allowed.`

**Examples:**
- ✅ `Alice`, `Warrior_01`, `孙悟空`, `npc_guard`
- ❌ `Alice Wang` (space), `Warrior-01` (hyphen), `npc.guard` (period), `Alice🌟` (emoji)

**Language consistency rule:** The language of `{CHARACTER_NAME}` determines the language of `{CLOTHING_FEATURES}`. See Step 0B.

Store the validated name as `{CHARACTER_NAME}`.

#### B. Clothing Features (Auto-detected or User-provided)

**Image-to-Image mode:** After receiving the reference image (Step 1), analyze it and derive a **concise clothing descriptor** automatically.

**Text-to-Image mode:** Since there is no reference image to analyze, the user must explicitly provide the clothing descriptor. Ask them after character name confirmation:

```
No reference image detected. To proceed with text-to-image generation, please describe the character's clothing:
- Dominant/outermost garment (e.g., coat, dress, armor)
- Primary color(s)
- Material or style if distinctive

Enter a concise clothing feature descriptor (max 32 chars, underscores as separators, no spaces or special characters):
```

**Language consistency (IMPORTANT):**
- If `{CHARACTER_NAME}` contains any CJK characters (Chinese, Japanese, Korean), `{CLOTHING_FEATURES}` MUST be in Chinese.
- If `{CHARACTER_NAME}` is purely ASCII (letters/numbers/underscores), `{CLOTHING_FEATURES}` MUST be in English (ASCII).
- They must match. Mixed-language pairs are NOT allowed.

**Requirements:**
- Maximum 32 characters
- No spaces — use underscores as separators
- No special ASCII characters (e.g., `!@#$%^&*()-+=[]{}|\:;"'<>,.?/`)
- No emoji
- Allowed: letters, numbers, underscores, CJK characters (when in Chinese mode)

**Auto-detection logic (img2img mode only):**

*English mode (when CHARACTER_NAME is ASCII):*
1. Identify the dominant/outermost garment (e.g., coat, dress, armor, robe, jacket)
2. Note primary color(s) (e.g., red, black, white, blue)
3. Note material or style if distinctive (e.g., leather, silk, military, casual, formal)
4. Combine into underscore-separated descriptor, prioritizing: `[color]_[material]_[garment]` or `[style]_[garment]`

*Chinese mode (when CHARACTER_NAME contains CJK):*
1. Identify the dominant/outermost garment (e.g., 外套, 连衣裙, 盔甲, 长袍)
2. Note primary color(s) (e.g., 红色, 黑色, 白色, 金色)
3. Note material or style if distinctive (e.g., 皮质, 丝绸, 军装, 休闲, 正式)
4. Combine into underscore-separated descriptor, prioritizing: `[颜色]_[材质]_[服装]` or `[风格]_[服装]`
5. Underscores are REQUIRED as separators even in Chinese mode (e.g., `红色_皮衣`, `黑色_正装`)

**Examples:**

English mode:
- `red_leather_coat`
- `black_formal_suit`
- `white_silk_dress`
- `golden_armor`

Chinese mode:
- `红色_皮衣`
- `黑色_正装`
- `白色_丝绸_连衣裙`
- `金色_盔甲`

**If the user wants to override (img2img mode):**
After auto-detection, present it to the user:

```
Based on the reference image, the auto-detected clothing feature is: {CLOTHING_FEATURES}
Confirm? Reply "confirm" to proceed, or enter a custom clothing feature (max 32 chars, underscores as separators, no spaces or special characters):
```

If the user provides a custom string, validate it with the same rules. Also validate language consistency against `{CHARACTER_NAME}`.

Store the final clothing descriptor as `{CLOTHING_FEATURES}`.

#### C. Confirm Before Proceeding

Only after BOTH `{CHARACTER_NAME}` and `{CLOTHING_FEATURES}` are confirmed, proceed to Step 1 and Step 2.

**img2img mode**: Auto-detected clothing is presented for user confirmation. User may accept or override.

**txt2img mode**: User-provided clothing descriptor must be validated (max 32 chars, underscores, language consistency, no special characters). Present it back to the user for confirmation before proceeding:
```
Character name: {CHARACTER_NAME}
Clothing features: {CLOTHING_FEATURES}

Confirm both are correct? Reply "confirm" to proceed, or tell me what to change.
```

---

### 1. Receive Input (Image OR Text Description)

At this step, determine which path to take based on what the user provided.

#### A. Image-to-Image Path (User uploaded reference image(s))

The user has uploaded at least one reference image. They may upload **multiple** reference images.

**Handling multiple reference images:**
1. Examine all uploaded images
2. Select the **clearest full-body or half-body shot** as the **primary source**
3. The primary source is the main input for all img2img transformations
4. Other images (close-ups of face details, clothing textures, accessories, alternative angles) can be used as **supplementary detail reference**
5. Do NOT blend multiple images into one — img2img uses a single source per generation

**Analyze the primary reference image:**
- Facial features, face shape, eye shape, nose, lips
- Skin tone and texture
- Hair color, style, length, texture
- Body type, build, proportions
- Clothing: every garment, color, pattern, fit, texture, how it drapes
- Footwear or bare feet: shoes, sandals, socks, bare feet, toe visibility, heel shape, and foot orientation
- Accessories: jewelry, glasses, belts, bags (if part of core design), weapons, tech
- **Identify transient objects to REMOVE**: crossbody bags, umbrellas, handheld clothing, shopping bags, drinks, phones being held, temporary props — these are NOT part of the character's default design
- Photorealism check: Is this a photo of a real person, or an illustration/3D render? (All outputs will be converted to photorealistic style regardless of source type)

Proceed to Step 2.

#### B. Text-to-Image Path (No reference image — text description only)

The user has not uploaded any images. Collect a detailed text description of the character.

**Prompt the user:**
```
No reference image detected. To generate the character from text, please provide a detailed description including:
- Physical appearance: face shape, skin tone, eye color, hair color/style/length, body type/build, height impression
- Clothing: every garment, color, material, fit, how it drapes
- Footwear or bare feet: shoes, sandals, socks, or barefoot
- Accessories: jewelry, glasses, belts, weapons, tech (if part of core design)
- Any distinctive features: scars, tattoos, freckles, beauty marks, moles, birthmarks

**IMPORTANT:** All generated images must be photorealistic. Do NOT apply artistic effects, anime stylization, illustration filters, 3D rendering looks, painterly effects, sketch styles, or any other non-photorealistic treatment. The output should look like a real photograph of a real person in a studio setting.
- Pose preference for preview: standing straight, T-Pose, arms extended horizontally, feet turned out 45°, neutral blank face
- Background preference for txt2img preview: no environmental background, no scenery, no room, no props; isolate the character on a plain neutral/white backdrop or transparent background if supported
```

**Store the full description as `{TEXT_DESCRIPTION}` for use in Step 3B.**

Proceed to Step 2 (create folder without `source_reference.jpg`).

### Standard Front View Pose Target

For `00_preview_front.png` and `turnaround_front.png`, use a clean studio front reference pose:
- Full body visible from head to feet, centered, upright, and square to camera
- Face, chest, hips, and knees oriented toward the camera, with a direct gaze
- Arms extended horizontally to the left and right at shoulder height, forming a straight T-pose-like line across the body
- Elbows straight or nearly straight; shoulders relaxed enough to look natural, not tense
- Hands open at the outer edges of the frame, palms facing camera, fingers visible and slightly separated
- **Feet turned out 45°**: legs straight, feet hip-width to shoulder-width apart, both feet fully visible, **toes pointing outward at exactly 45 degrees from center**, NOT pointing forward, NOT pointing inward. Knees face the camera; toes point 45° outward — this is intentional and NOT a contradiction.
- Preserve the reference footwear state. If barefoot, keep bare feet visible with natural toes and heels; do not invent shoes or socks.
- **Expression reset**: completely neutral blank face, no smile, no frown, staring straight ahead with direct forward gaze, mouth slightly open showing teeth detail, relaxed jaw, flat emotionless expression
- **Background**: neutral gray, white, or green, chosen based on contrast with the character's skin tone and clothing. Use neutral gray as the default; use white for dark/medium skin and dark clothing; use green for very light/pale skin or white/light clothing. Subtle shadow under feet.

Avoid front-view prompts where the arms extend forward toward the camera. Forward-reaching arms shorten or distort the silhouette and are not the desired front reference effect.

### Standard Side View Pose Target

For `02_side_view.png`, use a clean studio 90-degree side reference pose:
- Full body visible from head to feet, centered, upright, and shown in strict side profile
- Face, chest, hips, knees, and feet all oriented toward the same side; do not twist the torso toward camera
- Nose, lips, chin, forehead, ear, hair shape, and any glasses appear as a clear side silhouette
- Arms hang straight down naturally along the visible side of the body, close to the torso and thigh
- Elbows straight or nearly straight; hands relaxed beside the outer thigh, fingers pointing downward and visible
- Legs straight and close together in side profile; feet point in the same side direction, with heel and toe readable
- Preserve the reference footwear state. If barefoot, keep bare feet visible in side silhouette with readable toes, arch, sole, and heel; do not invent shoes or socks.
- **Expression reset**: completely neutral blank face, no smile, no frown, staring straight ahead (in profile direction), mouth slightly open showing teeth detail, relaxed jaw, flat emotionless expression
- neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing. Subtle shadow under feet.

Avoid 3/4 side views, turned shoulders, bent elbows, hands on hips, crossed legs, walking stance, or feet pointing toward the camera.

### 2. Create Output Folder

**Path format:**
```
~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v{N}
```

Where:
- `{CHARACTER_NAME}` — validated from Step 0A
- `{CLOTHING_FEATURES}` — validated from Step 0B
- `v{N}` — auto-incremented version starting at `v1`. If `v1` already exists, use `v2`, then `v3`, etc.

**Create directory structure:**
```bash
mkdir -p ~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v1
mkdir -p ~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v1/archive
```

**Archive subfolder:**
- `archive/` — Contains all original reference images and the approved preview image. These are archived originals, NEVER modified after placement.
  - `archive/source_reference.jpg` — Primary reference image (clearest full-body or half-body shot) **[img2img mode only]**
  - `archive/source_reference_2.jpg`, `archive/source_reference_3.jpg`, etc. — Additional supplementary reference images (if user uploaded multiple) **[img2img mode only]**
  - `archive/00_preview_front.png` — Approved preview (moved here after user confirmation) **[both modes]**

**Naming rule for multiple references (img2img mode):**
- Primary (clearest full-body/half-body): `source_reference.jpg`
- Supplementary images: `source_reference_2.jpg`, `source_reference_3.jpg` ... numbered sequentially
- If user uploaded only one image: only `source_reference.jpg` exists
- **Text-to-image mode:** No `source_reference.jpg` is created. The `archive/` folder only contains `00_preview_front.png` after approval.

**If the user requests modifications to an existing character/clothing combo:**
1. Keep the SAME `{CHARACTER_NAME}` and `{CLOTHING_FEATURES}`
2. Increment the version folder: `v2`, `v3`, etc.
3. Copy `source_reference.jpg` into the new version folder

**If the user wants a different clothing variant for the same character:**
1. Keep the SAME `{CHARACTER_NAME}`
2. Generate a NEW `{CLOTHING_FEATURES}` descriptor (e.g., `blue_armor` vs `red_armor`)
3. Start a NEW version chain under the new clothing folder: `v1`, `v2`, etc.

**Image-to-Image mode:** Copy the original reference image into the `archive/` subfolder (e.g., `archive/source_reference.jpg`).

**Text-to-Image mode:** Skip copying reference images. The `archive/` folder will only contain `00_preview_front.png` after Step 4 approval.

**Example folder tree after multiple runs (with multiple reference images):**
```
~/work/characters/
├── Alice/
│   ├── red_leather_coat/
│   │   ├── v1/
│   │   │   ├── archive/
│   │   │   │   ├── source_reference.jpg        # Primary (clearest full-body)
│   │   │   │   ├── source_reference_2.jpg    # Supplementary (face close-up)
│   │   │   │   ├── source_reference_3.jpg    # Supplementary (accessory detail)
│   │   │   │   └── 00_preview_front.png
│   │   │   ├── turnaround_front.png
│   │   │   ├── turnaround_side.png
│   │   │   ├── turnaround_back.png
│   │   │   ├── expressions_grid.png
│   │   │   ├── head_turn_grid.png
│   │   │   ├── ROLE.md
│   │   │   └── AGENTS.md
│   │   └── v2/          # modification of same outfit
│   │       ├── archive/
│   │       │   ├── source_reference.jpg
│   │       │   └── 00_preview_front.png
│   │       └── ...
│   └── blue_casual_dress/
│       └── v1/           # different outfit for same character
│           └── ...
└── Warrior_01/
    └── golden_heavy_armor/
        └── v1/
            └── ...
```

### 3. Generate Preview Candidates

Generate low-resolution preview candidates in a single batch, then present them as **one composite sheet** for user selection. The generation method and candidate count depend on the path chosen in Step 1.

**Why multiple candidates?**
- In img2img mode, different denoising values produce controlled variations while preserving the source person.
- In txt2img mode, different seeds should explore clearly different people and clothing directions before one candidate becomes the identity anchor.
- Showing all at once eliminates back-and-forth regeneration loops

#### A. Image-to-Image Preview Candidates

**Candidate generation parameters:**
- **Denoising/strength**: Use a spread — 0.35, 0.40, 0.45, 0.50, 0.55, 0.60
  - Lower (0.35-0.40): Stays very close to source, less pose change
  - Mid (0.45-0.50): Balanced transformation
  - Higher (0.55-0.60): More pose change, more drift risk
- **Resolution**: Low — approximately 512×768 or 640×960 per candidate (fast generation)
- **Prompt variations**: Keep the core prompt identical, only the denoising changes

**Preview sheet specifications:**
- **File name**: `preview_candidates.png`
- **Layout**: 16:9 horizontal sheet, **3 columns × 2 rows** = 6 cells
- **Cell labels**: Each cell has a visible number label (1, 2, 3, 4, 5, 6) in the top-left corner
- **Below each cell**: Print the denoising value used (e.g., "strength 0.40")
- **Source for all**: `archive/source_reference.jpg`
- **Base prompt** (same for all 6):
  ```
  full body front view, standing straight and centered, body square to camera, feet turned out 45 degrees with toes pointing outward, NOT pointing forward, NOT pointing inward, both feet fully visible, arms extended horizontally to the left and right at shoulder height, open hands at outer edges, palms facing viewer, fingers slightly separated, legs straight, feet hip-width to shoulder-width apart, preserve footwear or bare feet from the reference, if barefoot show natural toes and heels and do not add shoes, completely neutral blank face, no smile, no frown, staring straight ahead with direct forward gaze, mouth slightly open showing teeth detail, relaxed jaw, flat emotionless expression, background: neutral gray, white, or green, chosen based on contrast with character skin tone and clothing color (neutral gray for most cases; white for dark/medium skin and dark clothing; green for very light/pale skin or white/light clothing), subtle drop shadow
  Preserve: face, hairstyle, clothing, footwear or bare feet, body proportions, skin tone
  Remove: transient objects (bags, umbrellas, drinks, handheld items)
  ```

#### B. Text-to-Image Preview Candidates

When no reference image exists, generate the preview candidates from the user's text description (`{TEXT_DESCRIPTION}`) using **txt2img**.

**Candidate generation parameters:**
- **Candidate count**: Generate **10** candidates.
- **Seed variations**: Use 10 different random seeds to produce 10 distinct interpretations of the same description.
- **Variation target**: Candidates should show clearly different people and clearly different clothing interpretations. Vary face structure, hair, body type, garment silhouette, materials, and color accents while staying inside the user's core description and constraints.
- **If the user gave exact clothing requirements**: Preserve required garment types and mandatory colors, but still vary cut, fit, material, layering, trim, accessories, and styling across candidates.
- **Resolution**: Low — approximately 512×768 or 640×960 per candidate (fast generation)
- **Prompt**: Use `{TEXT_DESCRIPTION}` as the base prompt, with the standard front-facing pose requirements appended:
  ```
  [User's text description: {TEXT_DESCRIPTION}]
  full body front view, standing straight and centered, body square to camera, feet turned out 45 degrees with toes pointing outward, NOT pointing forward, NOT pointing inward, both feet fully visible, arms extended horizontally to the left and right at shoulder height, open hands at outer edges, palms facing viewer, fingers slightly separated, legs straight, feet hip-width to shoulder-width apart, completely neutral blank face, no smile, no frown, staring straight ahead with direct forward gaze, mouth slightly open showing teeth detail, relaxed jaw, flat emotionless expression, no environmental background, no room, no scenery, no props, no decorative backdrop, isolated character only on a plain white or neutral studio backdrop, transparent background if supported
  ```

**Preview sheet specifications:**
- **File name**: `preview_candidates.png`
- **Layout**: **5 columns × 2 rows** = 10 cells
- **Cell labels**: Each cell has a visible number label (1, 2, 3, 4, 5, 6, 7, 8, 9, 10) in the top-left corner
- **Below each cell**: Print the seed number used (e.g., "seed 1234567890")
- **Source for all**: The user's text description (`{TEXT_DESCRIPTION}`)
- **Background**: No scene background. Use only a plain neutral/white studio backdrop or transparent background if the tool supports it.
- **Photorealistic consistency**: All 10 candidates must maintain photorealistic quality. No artistic stylization, filters, or effects. The candidates should differ meaningfully in face, hair, clothing design, and body proportions so the user can choose a clear direction before the selected preview becomes the identity anchor.

### 4. User Selection & Approval Loop

Present the `preview_candidates.png` sheet. In img2img mode, show it alongside the original reference image. In txt2img mode, show only the candidate sheet because there is no original reference image.

```
Img2img mode:
Top: Your original reference image
Bottom: 6 AI-generated preview candidates (low-res, labeled 1-6)

Each candidate used a different transformation strength (labeled below the image).
Lower numbers = closer to your original photo.
Higher numbers = more pose transformation (may drift more from original face).

Txt2img mode:
10 AI-generated preview candidates in a 5×2 sheet (low-res, labeled 1-10)
Each candidate should be a distinct person and clothing interpretation.
No scene background is needed; judge the character only.
```

Please compare all candidates:
- In img2img mode, which candidate has the face that looks most like the reference?
- In txt2img mode, which candidate has the strongest character direction and best face design?
- Which hair color, style, and length best match the intended character?
- Which outfit direction is strongest (garments, colors, patterns, materials, fit)?
- Which has the best pose (T-Pose, feet turned out 45°, arms extended)?
- Were transient objects (bags, umbrellas, etc.) removed?

Reply with ONE of:
- "Pick N" / "Choose N" / "N" → I will upscale candidate N to full resolution and use it as the pipeline anchor
- "Pick N, but adjust..." → I will use candidate N as base, apply your adjustments, and regenerate candidates
- "None look right" → I will adjust the base prompt and regenerate all candidates
- "Use original" (img2img mode only) → I will skip AI preview and use your original photo as the source for all generation

**Selection behavior:**
- If user picks a candidate number: Upscale that candidate to full resolution, save as `archive/00_preview_front.png`, and use it as the source anchor
  - **img2img mode**: Use the original `archive/source_reference.jpg` as the img2img source for Step 6
  - **txt2img mode**: Use the upscaled `archive/00_preview_front.png` as the img2img source for Step 6 (since there is no original reference photo)
- If user wants adjustments: Note which candidate was closest, apply adjustments to the prompt, regenerate candidates with the same count and strategy for the current mode, present again
- If user says "none look right" after 2-3 rounds:
  - **img2img mode**: Offer to use the original reference photo directly (skip AI preview transformation)
  - **txt2img mode**: Ask the user to refine their text description with more detail (e.g., specific face shape, hair color, clothing details, art style). The description may be too vague for consistent generation.

**After approval:**
- Upscale selected candidate to full resolution
- Save as `archive/00_preview_front.png`

### 5. Analyze Body Metrics from Preview

After the preview is saved, analyze the **upscaled front-facing preview** (`archive/00_preview_front.png`) to estimate the character's physical metrics. These values are used for future character interaction scenarios (e.g., proportional consistency when multiple characters share a scene).

**Note:** This step works identically for both img2img and txt2img modes. In txt2img mode, the preview is the only visual reference, so metric estimation may be slightly less precise than when an original photo is available.

**Auto-estimation rules (from visual analysis of the preview):**
- **Age**: Estimate apparent age from facial features, skin texture, and overall appearance
- **Gender**: Identify from facial structure, body shape, and hairstyle (ask user if ambiguous)
- **Barefoot Height**: Estimate total stature in centimeters from head-to-toe proportion within the frame
- **Arm Span**: Measure fingertip-to-fingertip width in the T-Pose, estimate in cm
- **Leg Length**: Estimate from hip joint to heel as a proportion of total height
- **Bust/Chest**: Estimate circumference at widest chest point in cm
- **Waist**: Estimate circumference at narrowest torso point in cm
- **Hip**: Estimate circumference at widest hip point in cm
- **Head Circumference**: Estimate in cm based on head width in the image
- **Head Length**: Estimate from chin to crown in cm
- **Shoe Size**: Estimate based on foot length visible in the preview (relative to height and leg proportions). Provide the actual foot length in centimeters first, then the corresponding size in metric (EU/CN, e.g., "24cm / EU 38 / CN 240") and imperial (US/UK, e.g., "US Women's 7") formats if gender is identifiable.

**Present the estimated metrics to the user:**

```
Based on the approved preview image, I have auto-estimated the following body metrics:

- Age: {age}
- Gender: {gender}
- Barefoot Height: {height} cm
- Arm Span: {arm_span} cm
- Leg Length: {leg_length} cm
- Bust/Chest: {bust} cm
- Waist: {waist} cm
- Hip: {hip} cm
- Head Circumference: {head_circumference} cm
- Head Length: {head_length} cm
- Shoe Size: {foot_length_cm} cm ({shoe_size})

Please review. Are these values consistent with your mental model of the character?
Reply with:
- "Confirm" / "Looks good" / "Yes" → I will save these to ROLE.md
- Adjust any values → Provide the corrected numbers and I will update them
- "I don't know" → I will leave fields marked as [estimated] for you to fill in later
```

**Validation rule:**
- The user may adjust any value, but if a value deviates **significantly** from the visual evidence (e.g., the preview clearly shows a petite character but user claims 190cm), warn: `This value appears inconsistent with the preview image. Proceed anyway? (yes/no)`
- If user says "I don't know" or leaves fields blank, mark them as `[estimated — please verify]` in ROLE.md

**After metrics are confirmed:**
- Generate `ROLE.md` (see Step 7)
- Proceed to Step 6

### 6. Generate Full Image Set via Image-to-Image

Once preview is approved, generate all 5 final images via img2img transformation.

**Source for every image:**
- **img2img mode**: The original `archive/source_reference.jpg`
- **txt2img mode**: The approved `archive/00_preview_front.png` (used as the img2img anchor since there is no original reference photo)

**Note:** Even in txt2img mode, all final images (turnaround, expressions, head turns) are generated via img2img from the approved preview. This ensures face and clothing consistency across the entire set.

**General img2img prompt pattern:**
```
[Base: archive/source_reference.jpg]
Transform to: [desired pose / expression / angle]
Preserve: face structure, hairstyle, clothing, body proportions, skin tone
Remove: transient objects
Background: neutral gray, white, or green, chosen based on contrast with character skin tone and clothing
```

#### A. Turnaround Views (3 separate images)

Generate **three separate full-body view images** instead of a single composite sheet:
- `turnaround_front.png`
- `turnaround_side.png`
- `turnaround_back.png`

**Image specifications:**
- **Aspect ratio**: vertical portrait, preferably 9:16 (2160×3840 pixels) or the highest available vertical full-body resolution
- **Framing**: one centered full-body character per image, head to feet fully visible, no grid, no labels, no borders
- **Background**: neutral gray, white, or green, chosen based on contrast with the character's skin tone and clothing (neutral gray as default; white for dark/medium skin and dark clothing; green for very light/pale skin or white/light clothing)

**`turnaround_front.png` — Front View:**
- Transform to: full body front view, standing straight and centered, body square to camera, feet turned out 45 degrees with toes pointing outward, NOT pointing forward, NOT pointing inward, both feet fully visible, arms extended horizontally to the left and right at shoulder height, elbows straight or nearly straight, open hands at outer edges, palms facing camera, fingers slightly separated, legs straight, feet hip-width to shoulder-width apart, preserve footwear or bare feet from the reference, if barefoot show natural toes and heels and do not add shoes, completely neutral blank face, no smile, no frown, staring straight ahead with direct forward gaze, mouth slightly open showing teeth detail, relaxed jaw, flat emotionless expression, background: neutral gray, white, or green, chosen based on contrast with character skin tone and clothing color (neutral gray for most cases; white for dark/medium skin and dark clothing; green for very light/pale skin or white/light clothing), subtle shadow
- Preserve: face, hair, clothing, footwear or bare feet, proportions, skin tone

**`turnaround_side.png` — Side View:**
- Transform to: full body strict 90-degree side profile facing left, standing upright and centered, face/chest/hips/knees/feet all oriented to the same side, nose/lips/chin/forehead/ear/hair silhouette clearly visible, arms hanging straight down close to the body, elbows straight or nearly straight, relaxed hands beside outer thighs, fingers pointing downward and visible, legs straight and close together, feet pointing left with heel and toe readable, preserve footwear or bare feet from the reference, if barefoot show natural toes, arch, sole, and heel in side silhouette and do not add shoes, completely neutral blank face, no smile, no frown, staring straight ahead in profile direction, mouth slightly open showing teeth detail, relaxed jaw, flat emotionless expression, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing, subtle shadow
- Preserve: face profile, hair silhouette, clothing side seams and drape, footwear or bare feet, body proportions
- **Note:** Side view from img2img naturally causes more facial drift than front view. Manage expectations.

**`turnaround_back.png` — Back View:**
- Transform to: full body back view, show back of clothing and hair from behind, same neutral stance, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing, subtle shadow
- Preserve: hair length from behind, clothing back details, body proportions

#### B. Expression Grid (1 composite image)

Generate a single **3×3 square grid montage** (`expressions_grid.png`) containing 9 facial close-ups. This is the ONLY expression output — no separate individual expression files.

**Grid layout:**
```
[Joy]        [Sadness]      [Anger]
[Surprise]   [Neutral]      [Fear]
[Disgust]    [Determination][Exhausted]
```

**Each cell is a square (1:1) facial close-up.** Generate the 9 cells from the source reference via img2img, then composite into the grid.

**Cell 1 — Joy (top-left):**
- Transform to: square aspect ratio, centered facial close-up, genuine happiness, eye crinkles, lifted cheeks, warm smile, head slightly tilted, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 2 — Sadness (top-center):**
- Transform to: square aspect ratio, centered facial close-up, drooping features, glistening eyes or tears, downcast gaze, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 3 — Anger (top-right):**
- Transform to: square aspect ratio, centered facial close-up, furrowed brows, tense jaw, flared nostrils, tight lips, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 4 — Surprise (middle-left):**
- Transform to: square aspect ratio, centered facial close-up, wide eyes, raised brows, open mouth, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 5 — Neutral (center):**
- Transform to: square aspect ratio, centered facial close-up, completely neutral blank face, no smile, no frown, relaxed features, flat emotionless resting face, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 6 — Fear (middle-right):**
- Transform to: square aspect ratio, centered facial close-up, wide eyes with whites showing, raised inner brows, tense mouth, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 7 — Disgust/Contempt (bottom-left):**
- Transform to: square aspect ratio, centered facial close-up, disgusted expression, wrinkled nose, raised upper lip, sneer or curled lip, narrowed eyes, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 8 — Determination/Grit (bottom-center):**
- Transform to: square aspect ratio, centered facial close-up, fierce determined expression, clenched jaw, intense focused eyes, slight brow furrow, tight mouth, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell 9 — Exhausted/Weak (bottom-right):**
- Transform to: square aspect ratio, centered facial close-up, exhausted weak expression, drooping eyelids, heavy tired eyes, slack facial muscles, slightly lowered head, faintly parted lips, no smile, low energy, neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Output file:** `expressions_grid.png`
- 3×3 grid with equal-sized square cells
- No borders between cells, or a thin uniform border (1-2px)
- Background of the composite is neutral gray, white, or green, chosen based on contrast with the character's skin tone and clothing
- All 9 images must be the same pixel dimensions within the grid
- Preserve across all cells: face structure, hairstyle, skin tone, lighting angle

**Critical constraints for expressions:**
- All 9 cells use the SAME source image (the reference)
- Head size and position must be consistent across all 9 cells
- Lighting angle must match the turnaround views
- Face structure (bone structure, face shape) should stay recognizable even as expression changes

#### C. Head Turn Grid (1 composite image)

Generate a **3×3 square grid** (`head_turn_grid.png`) showing **head rotation angles**.

**Grid layout:**
```
[Front]      [3/4-Left]   [Profile-Left]
[3/4-Right]  [Back]       [Profile-Right]
[Head-Down]  [Head-Up]    [Tilt-Right]
```

**Cell specifications:**
- Each cell is a square (1:1) head-and-shoulders close-up
- Neutral blank expression across all cells (no emotion variation)
- Consistent lighting angle
- neutral gray, white, or green background, chosen based on contrast with the character's skin tone and clothing

**Cell details:**
- **Front**: Face directly toward camera, standard front view
- **3/4-Left**: Head turned approximately 45 degrees to the left, both eyes visible
- **Profile-Left**: Strict 90-degree side profile facing left, only one eye visible
- **3/4-Right**: Head turned approximately 45 degrees to the right, both eyes visible
- **Back**: Back of head, showing hair and neck from behind
- **Profile-Right**: Strict 90-degree side profile facing right
- **Head-Down**: Head tilted downward, looking at ground, chin tucked
- **Head-Up**: Head tilted upward, looking at sky, chin raised
- **Tilt-Right**: Head tilted sideways to the right (curious/playful angle)

**After generating all 5 final images, verify completion:**

1. **File count check**: Confirm all 6 image files exist in the output folder:
   - `archive/00_preview_front.png`
   - `turnaround_front.png`
   - `turnaround_side.png`
   - `turnaround_back.png`
   - `expressions_grid.png`
   - `head_turn_grid.png`

2. **Partial failure handling**: If any individual image fails to generate:
   - **Retry once** with the same prompt and source
   - If retry fails: Generate a placeholder text note in the output folder documenting the missing file (e.g., `MISSING_head_turn_grid.txt` explaining what should have been there)
   - **Do NOT abort the entire pipeline** for a single failed image. Continue generating the remaining files.
   - Document the failure in AGENTS.md under `Known Issues` or `Version History`

3. **Only after all possible images are generated**, proceed to Step 7.

### 7. Generate ROLE.md

Create a `ROLE.md` file containing the user-confirmed body metrics for future character interaction reference.

```markdown
# [Character Name] — Role & Physical Metrics

## Identity
- **Name**: [Character name]
- **Character Directory Name**: `{CHARACTER_NAME}`
- **Clothing Features**: `{CLOTHING_FEATURES}`
- **Save Path**: `~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v{N}`

## Physical Metrics (from preview analysis + user confirmation)
- **Age**: [years] (Apparent: [description])
- **Gender**: [Male/Female/Non-binary/etc.]
- **Barefoot Height**: [height] cm
- **Arm Span**: [arm_span] cm
- **Leg Length**: [leg_length] cm (from hip to heel)
- **Bust/Chest**: [bust] cm
- **Waist**: [waist] cm
- **Hip**: [hip] cm
- **Head Circumference**: [head_circumference] cm
- **Head Length**: [head_length] cm (chin to crown)
- **Shoe Size**: [foot_length_cm] cm ([shoe_size] e.g., "EU 38 / CN 240 / US Women's 7")

## Proportions Summary
- **Head-to-Body Ratio**: [e.g., 1:7.5]
- **Leg-to-Height Ratio**: [e.g., 0.48]
- **Arm Span-to-Height Ratio**: [e.g., 1.02]
- **Shoulder Width**: [estimated] cm

## Notes for Multi-Character Scenes
- When standing next to a 170cm reference character, this character's eye level is at [X] cm.
- Recommended camera height for eye-level dialogue shots: [Y] cm from ground.
- Handshake grip height: approximately [Z] cm from ground.

## Source
- **Metrics derived from**: `archive/00_preview_front.png` (upscaled preview)
- **Confirmed by user**: [Yes / Partially — some fields marked as estimated]
- **Last updated**: [Timestamp]

## Version History
- v1: Initial metrics ([date]) — Based on preview analysis
```

**Critical rule for metrics:**
- All values must be **visually consistent** with `archive/00_preview_front.png`
- If a field was user-adjusted, note the original auto-estimate and the final value
- Mark any uncertain fields as `[estimated — please verify]`

### 8. Generate AGENTS.md

Create an `AGENTS.md` file documenting the character and the transformation pipeline.

```markdown
# [Character Name or Descriptor] — Character Profile

## Basic Information
- **Name**: [Character name or "Unnamed"]
- **Character Directory Name**: `{CHARACTER_NAME}` (as provided by user)
- **Clothing Features**: `{CLOTHING_FEATURES}` (auto-detected or user-confirmed)
- **Save Path**: `~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v{N}`
- **Role Metrics**: See `ROLE.md` for full body measurements
- **Gender**: [Male/Female/Non-binary/etc.]
- **Apparent Age**: [e.g., Late teens, mid-20s, elderly]
- **Source Image**: `archive/source_reference.jpg` (user-provided reference, archived) [img2img mode] OR `archive/00_preview_front.png` (txt2img-generated preview, archived) [txt2img mode]
- **Generation Method**: Image-to-Image Transformation (img2img mode) OR Text-to-Image Preview + Image-to-Image Transformation (txt2img mode)
- **Style**: Strictly photorealistic. All outputs look like real photographs of a real person in a studio setting. No artistic effects, stylization, or special effects.

## Physical Appearance

### Face & Head
- **Face shape**: [e.g., Oval, angular, round]
- **Skin tone**: [Specific description]
- **Eye color & shape**: [e.g., "Hazel, almond-shaped with slight upturn"]
- **Hair**: [Color, style, length, texture]
- **Distinctive facial features**: [Scars, freckles, beauty marks, etc.]

### Body
- **Build/Physique**: [e.g., "Athletic and toned, broad shoulders"]
- **Height impression**: [Tall, average, petite, towering]
- **Proportions**: [Any notable proportions]

### Clothing & Accessories
- **Full outfit description**: [Detailed description of every garment]
- **Colors & materials**: [Primary colors, fabric types, textures]
- **Accessories**: [Core accessories that are part of the design]
- **Removed transient objects**: [List any bags, umbrellas, drinks, etc. that were removed]

## Generation Pipeline
- **Primary source image**: `archive/source_reference.jpg` (archived original, NEVER modified) [img2img mode] OR N/A [txt2img mode]
- **Supplementary reference images**: `archive/source_reference_2.jpg`, `archive/source_reference_3.jpg`, etc. (if user uploaded multiple) [img2img mode only]
- **Preview image**: `archive/00_preview_front.png` (archived after approval) [both modes]
- **Transformation method**:
  - **img2img mode**: Image-to-image (img2img) using primary source only
  - **txt2img mode**: Text-to-image (txt2img) for preview generation, then image-to-image (img2img) from the approved preview for all subsequent images
- **Base preserved**: Face structure, hairstyle, clothing, body proportions, skin tone
- **Footwear/bare feet preserved**: Match the source exactly. If the source is barefoot, keep bare feet visible and do not add shoes or socks.
- **Expected drift**: Side view face may differ slightly from front view; extreme expressions may alter face shape; head angles may affect hair silhouette
- **Photorealism enforcement**: All outputs are photorealistic studio photographs. If the source was an illustration, it was converted to photorealistic style during generation.

## Generated Assets — Image Descriptions

### Archive (original references + approved preview, never modified)
| File | Description | Purpose |
|------|-------------|---------|
| `archive/source_reference.jpg` | **Primary reference** — clearest full-body or half-body shot uploaded by user. | Main img2img source for all transformations. **[img2img mode only]** |
| `archive/source_reference_2.jpg` | **Supplementary reference #1** (if applicable) — close-up, detail shot, or alternate angle. | Detail reference for facial features, clothing textures, accessories. NOT used as img2img source. **[img2img mode only]** |
| `archive/source_reference_3.jpg` | **Supplementary reference #2** (if applicable) — additional detail or angle. | Detail reference only. NOT used as img2img source. **[img2img mode only]** |
| `archive/00_preview_front.png` | img2img transformation of primary source to standard front-facing pose (img2img mode) OR txt2img-generated front-facing preview (txt2img mode). Moved to `archive/` after user approval. | Archive of the approved pipeline checkpoint. **[both modes]** |

### Turnaround Views
| File | Layout | Description | Purpose |
|------|--------|-------------|---------|
| `turnaround_front.png` | 9:16 vertical full-body image | Front full-body view with arms extended horizontally, feet visible, neutral blank face. | Primary front proportions and facial anchor. |
| `turnaround_side.png` | 9:16 vertical full-body image | Strict 90-degree side profile facing left. Side view note: facial drift may occur. | Side silhouette and profile reference. |
| `turnaround_back.png` | 9:16 vertical full-body image | Full-body back view showing hair and clothing from behind. | Back silhouette and costume reference. |

### Expression Grid
| File | Layout | Description | Purpose |
|------|--------|-------------|---------|
| `expressions_grid.png` | 3×3 grid | Composite montage of 9 expressions (Joy, Sadness, Anger, Surprise, Neutral, Fear, Disgust, Determination, Exhausted) in a square grid. Center cell is Neutral. | Quick overview of all emotional states. |

### Head Turn Grid

| File | Layout | Description | Purpose |
|------|--------|-------------|---------|
| `head_turn_grid.png` | 3×3 grid | Head rotation angles: Front, 3/4-Left, Profile-Left, Back, 3/4-Right, Profile-Right, Head-Down, Head-Up, Tilt-Right. | Head movement reference for video. |

## Usage Notes for AI Agents / Artists
- **Source anchoring**: All images derive from `archive/source_reference.jpg` via img2img (img2img mode) OR from `archive/00_preview_front.png` via img2img (txt2img mode)
- **Photorealism**: All images are strictly photorealistic. Do NOT apply artistic stylization, filters, or effects when using these references for downstream generation.
- **Known drift zones**: Side view face, extreme expressions, back view hair length may differ from reference
- **Critical consistency anchors**: [List 3-5 features that should stay consistent]
- **Color palette**: [List primary colors]

## Version History
- v1: Initial generation ([date]) — Based on source_reference.jpg via img2img (img2img mode) OR based on text description via txt2img + img2img (txt2img mode) — saved to `~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v1`
```

## File Naming Convention

```
archive/                  # Archive subfolder — all original references + approved preview (never modified)
  ├── source_reference.jpg        # Primary reference (clearest full-body/half-body)
  ├── source_reference_2.jpg      # Supplementary reference #1 (if uploaded)
  ├── source_reference_3.jpg      # Supplementary reference #2 (if uploaded)
  └── 00_preview_front.png      # Approved preview checkpoint
turnaround_front.png    # 9:16 vertical full-body image — Front view
turnaround_side.png     # 9:16 vertical full-body image — Side view
turnaround_back.png     # 9:16 vertical full-body image — Back view
expressions_grid.png     # 3x3 expression grid (9 emotions in one composite)
head_turn_grid.png        # 3x3 grid — Head rotation angles (9 angles)

```

**Documentation files:**
- `ROLE.md` — Character body metrics and proportions (for multi-character scene consistency)
- `AGENTS.md` — Character profile, image descriptions, generation pipeline, and version history

## Critical Quality Rules

1. **Reference Image OR Text Description is Mandatory**: This skill requires either a user-provided reference image OR a detailed text description. If neither is provided, stop and ask for one.

2. **Image-to-Image is the Core Method for Final Outputs**: All final images (turnaround views, expressions, head turns) must be generated via img2img. The only exception is the preview candidate generation in txt2img mode, which uses txt2img to create the initial preview from a text description.

3. **Source Anchoring**: The reference image is the anchor for all transformations:
   - Face structure derives from the source
   - Hair derives from the source
   - Clothing derives from the source
   - Skin tone derives from the source
   - Body proportions derive from the source

4. **Photorealism is Mandatory — No Artistic Effects**: All generated images must be strictly photorealistic. The output must look like a real photograph of a real person in a studio setting.
   - **Forbidden**: Anime stylization, illustration filters, painterly effects, sketch styles, 3D rendering looks, glow effects, lens flares, chromatic aberration, HDR over-processing, cinematic color grading, bokeh effects, motion blur, or any other artistic/special effect treatment.
   - **Allowed**: Realistic studio lighting (neutral, daylight, overcast, sunset, night, stage, etc.) — but these must still look like real photographs, not stylized artwork.
   - **If the user requests artistic effects**: Reject politely. Explain that this skill only produces photorealistic reference sheets for production use.

5. **Denoising/Strength Guidelines**:
   - Front view: low strength (0.3-0.5) — pose changes but face stays very close
   - Side view: medium strength (0.5-0.7) — angle change requires more transformation
   - Expressions: medium strength (0.5-0.7) — face changes but structure stays anchored
   - Dynamic poses: medium-high strength (0.6-0.8) — full body transformation
   - **Rule**: Lower strength = closer to source but less pose change. Higher strength = more pose change but more drift.

5. **No Text in Images**: Never include text labels, annotations, or watermarks.

6. **Transient Object Removal**: Bags, umbrellas, handheld clothing, drinks, phones, and other temporary props are removed from all outputs unless the user explicitly requests them.

7. **Background Strategy**: neutral gray, white (`#FFFFFF`), or green (`#00FF00`). Choose based on contrast with the character's skin tone and clothing color — use **neutral gray** as the default for most cases; use **white** for dark/medium skin tones and dark clothing; use **green** for very light/pale skin tones or white/light clothing. Goal: maximum separation between character silhouette and background. Subtle drop shadow.

8. **Lighting**: Neutral global illumination. Consistent light direction across all images.

9. **Footwear / Bare Feet Consistency**: Treat footwear or bare feet as part of the character design. Preserve shoes, sandals, socks, or bare feet from the source reference. If the source is barefoot, keep natural bare feet visible in full-body views, with readable toes/heels in front view and toes/arch/sole/heel in side view. Do NOT invent shoes, socks, or covered feet unless the user explicitly asks.

## Limitations

Be honest with the user about what each mode can and cannot do:

### Image-to-Image (img2img) Path Limitations

**What img2img does well:**
- Keeps the same face when pose changes slightly (front to slight turn)
- Preserves clothing colors, patterns, and fit
- Maintains body proportions and build
- Keeps hairstyle consistent

**What img2img struggles with:**
- Full 90-degree side view: the face may look like a different person because the model must invent the profile from a front reference
- Extreme expressions: joy/surprise/anger may alter face shape or make the person look slightly different
- Back view: hair length and back-of-head details may not match reference exactly
- Dynamic action poses: running/jumping may cause clothing and body to look different

### Text-to-Image (txt2img) + Image-to-Image Path Limitations

**What txt2img + img2img does well:**
- Allows character creation when no reference photo exists
- The approved preview becomes a consistent anchor for all subsequent img2img transformations
- Multiple preview candidates let the user choose the best interpretation of their description

**What txt2img + img2img struggles with:**
- Face consistency depends entirely on the quality of the approved preview. If the preview face is unclear, all subsequent images may have inconsistent faces.
- Clothing details may differ between the preview and subsequent img2img outputs because the initial txt2img interpretation may not perfectly match the user's mental model.
- Body proportions in the preview may be slightly off (e.g., longer/shorter legs, wider/narrower shoulders) because txt2img does not have a real photo to anchor proportions.
- Side views and back views require the model to invent what the character looks like from angles not shown in the preview, which may cause more drift than img2img from a real photo.
- The user must provide a **very detailed description** to minimize ambiguity. Vague descriptions lead to inconsistent results.

## Handling Modifications

1. Keep the SAME `{CHARACTER_NAME}` and `{CLOTHING_FEATURES}`
2. Create a NEW version folder: `v2`, `v3`, etc. under the same clothing folder
3. **img2img mode**: Copy `source_reference.jpg` into the new version folder
   **txt2img mode**: No `source_reference.jpg` to copy. The new version starts from the text description again.
4. Copy AGENTS.md as a starting template
5. Generate a new `00_preview_front.png` with adjusted transformation prompt (img2img) or adjusted text description (txt2img)
6. Present preview and wait for approval
7. Only after approval, regenerate the full set
8. Update modification history in AGENTS.md under `Version History`

## Edge Cases

- **No image uploaded**: If the user has not uploaded an image, ask them to provide a detailed text description instead. The skill supports text-to-image mode when no reference photo is available.
- **Multiple reference images**: Use the clearest full-body or half-body shot as the primary source (`source_reference.jpg`). Save all supplementary images to `archive/` as `source_reference_2.jpg`, `source_reference_3.jpg`, etc. Use supplementary images for detail reference (facial features, clothing textures, accessories) but NOT as direct img2img sources. Primary source only for transformations.
- **Reference is already a side view or back view**: Inform the user that img2img works best with a clear front-facing or 3/4 view reference. Side-view-to-front-view transformation is harder and may produce lower quality.
- **No image uploaded (txt2img mode)**: If the user chooses text-to-image mode, ensure the text description is detailed enough for consistent generation. Ask follow-up questions if the description is vague (e.g., "What is the hair color and length?", "What is the face shape?"). **Remind the user that all outputs are photorealistic — no anime, illustration, or 3D styles allowed.**
- **Reference is an illustration, not a photo**: The source may be an illustration, but all outputs must be photorealistic. The img2img transformation will convert the illustrated character into a photorealistic version while preserving their design.
- **Reference is very low resolution**: Warn the user that low-res sources produce low-res outputs. Recommend they provide a higher resolution image.
- **User wants a non-photorealistic style** (e.g., "make it anime", "make it look like a painting", "add a glow effect"): **Reject the request.** All outputs must be strictly photorealistic. Explain: "This skill only generates photorealistic reference sheets. Artistic stylization, filters, glow effects, and non-realistic treatments are not supported. The output will always look like a real photograph of a real person."
- **User wants to change the lighting dramatically** (e.g., "make it look like a movie poster"): Reject if it involves artistic grading, lens flares, or dramatic color shifts. All outputs use neutral studio lighting to maintain consistency. If the user needs different lighting for a specific scene, that should be handled in downstream generation, not in this reference sheet pipeline.
- **User says "this doesn't look like them" on preview (img2img mode)**: Explain img2img limitations honestly. Do NOT try to force img2img to do something it cannot do. Offer to stop and use only the original reference photo instead.
- **User says "this doesn't look like them" on preview (txt2img mode)**: Explain that txt2img creates a new face from text, so the result may not match their mental image. Ask them to refine the text description with more specific details (face shape, eye color, hair texture, etc.) or consider finding a reference photo for better consistency.
