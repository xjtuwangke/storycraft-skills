---
name: character-scene-composer
description: Compose one or more existing character folders into a prompted scene image while preserving each character's face, clothing, body features, and ROLE.md physical metrics. Use this skill whenever the user asks to generate, edit, arrange, stage, composite, or prompt an image scene using saved character folders, turnaround references, AGENTS.md, ROLE.md, multiple roles, multi-character interactions, or Chinese requests such as "把这些角色组合成一个场景", "按提示词编排场景", "严格保留角色相貌/服装/身体特征". This skill is especially important when character identity consistency and not loading all reference images at once matter.
---

# Character Scene Composer

Create a scene image from one or more existing character folders. Each character folder is expected to contain:

- `AGENTS.md` documenting the character profile, available images, reference usage notes, known drift areas, and any extra images.
- `ROLE.md` documenting body metrics and proportional constraints.
- Turnaround images such as `turnaround_front.png`, `turnaround_side.png`, and `turnaround_back.png`.
- Optional extra images in the root or `archive/` folder.

The output scene should follow the user's scene prompt while preserving each character's identity, outfit, body characteristics, and metric relationships.

## Core Principle

Treat each character folder as a production character bible, not as a loose moodboard. The scene prompt controls staging, pose, camera, lighting, environment, expression, and interaction. The character files control identity, costume, proportions, and body metrics.

Do not load every reference image by default. Read the text files first, build a short character brief, then select only the images needed for the requested shot.

## Required Inputs

Ask for missing information only when it cannot be inferred:

- Character folder path(s), or enough information to locate them.
- Scene prompt describing the desired action, environment, camera, mood, and output format.
- Optional output path or filename.

If a requested character folder is ambiguous, ask the user to choose the exact folder before generating.

## Workflow

### 1. Resolve Character Folders

For each character:

1. Locate the character version folder, usually similar to:
   `~/work/characters/{CHARACTER_NAME}/{CLOTHING_FEATURES}/v{N}`
2. Confirm the folder contains `AGENTS.md` and `ROLE.md`.
3. If multiple versions exist and the user did not specify one, use the newest version only if it is clearly the latest intended version. Otherwise ask.
4. Do not assume two folders describe the same character just because their names are similar.

### 2. Read Text Guidance First

For each character, read these files before loading images:

1. `AGENTS.md`
2. `ROLE.md`

Extract a compact role card:

```markdown
## [Internal Character Label]
- Folder: [path]
- Identity anchors: face shape, eyes, nose, mouth, skin tone, hair, distinctive marks
- Clothing anchors: garments, colors, materials, fit, accessories that must stay
- Body anchors: build, height impression, proportions, distinctive physical features
- Metrics: height, arm span, leg length, chest/bust, waist, hip, head size, shoe/foot size
- Reference files available: front/side/back/expression/head-turn/extra images
- Known drift risks from AGENTS.md
- Must-not-change features
```

The role card is for prompt construction and review. Keep it concise enough that multi-character scenes stay manageable.

### 3. Select Reference Images Progressively

Choose the smallest useful reference set for the requested shot. Start with the minimum, then add references only if the prompt requires them or the first generation drifts.

Default selection:

- Visible full-body character: load `turnaround_front.png`.
- Strict side or profile pose: add `turnaround_side.png`.
- Back-facing pose or rear costume detail: add `turnaround_back.png`.
- Specific expression: add `expressions_grid.png` only if needed.
- Specific head angle: add `head_turn_grid.png` only if needed.
- Face ambiguity or identity drift risk: add the primary anchor named in `AGENTS.md`, usually `archive/source_reference.jpg` or `archive/00_preview_front.png`.
- Accessories, props, tattoos, textures, or costume details: load only the specific extra image that `AGENTS.md` identifies as relevant.

Do not bulk-load the entire folder. A good first pass is usually 1-2 images per character. For crowded scenes, prefer one canonical full-body reference per character plus the text role cards.

### 4. Preserve Metrics And Relative Scale

Use `ROLE.md` as the source of truth for body metrics. Apply these constraints in the scene:

- Height differences between characters.
- Eye-line and shoulder-line relationships.
- Limb length, torso/leg ratio, and build.
- Chest/bust, waist, hip, head size, and shoe/foot proportions when visible.
- Camera height and perspective so metric differences remain believable.

When characters interact physically, use the metrics to place hands, shoulders, hips, and eye lines at plausible heights. Do not stretch, shrink, or beautify a character to fit the composition.

### 5. Compose The Scene Prompt

Build a generation prompt with separate sections. Keep character identity constraints separate from scene direction so the model does not blend characters together.

Recommended structure:

```text
Create one photorealistic scene image.

Scene:
[User's scene prompt, camera, environment, lighting, mood, aspect ratio]

Character A:
[Identity anchors from AGENTS.md]
[Clothing anchors from AGENTS.md]
[Body anchors and ROLE.md metrics]
[Pose/expression/action in this scene]

Character B:
[Same structure]

Composition:
[Blocking, distance, foreground/background, who looks at whom, hand placement, scale relationships]

Strict preservation:
- Preserve each character's exact face identity, hairstyle, skin tone, clothing design, accessories, body type, and ROLE.md metrics.
- Do not merge facial features, swap clothing, change body proportions, or invent new default outfits.
- Do not simplify distinctive marks, footwear state, or accessories documented as permanent.
- Keep each character visually distinct and consistent with their own folder.
```

If the user's prompt conflicts with a character's fixed identity, outfit, or body metrics, keep the character definition fixed and adapt the scene. If the user explicitly asks to change a fixed feature, explain that this is a character modification request and should create a new character version or outfit variant before scene composition.

### 6. Generate Or Edit The Image

Use the available image generation or image editing tool with the selected references. If the tool supports image-to-image or reference-image conditioning, pass only the selected images from Step 3.

Prefer a single coherent scene generation over manual collage. Manual compositing is acceptable only when the user explicitly wants a composite/edit workflow or when the image generation tool cannot preserve multiple identities reliably.

After generation, inspect the output if possible:

- Face identity per character.
- Clothing accuracy per character.
- Body metric consistency and relative scale.
- Scene prompt compliance.
- No character blending, swapped outfits, duplicated faces, or invented accessories.
- Hands, feet, and contact points are plausible for the requested interaction.

If any critical anchor drifts, do a targeted regeneration. Add only the missing reference needed to fix that drift, such as an expression grid for expression drift or side view for profile drift.

### 7. Save Outputs

Unless the user specifies another destination, create:

```text
~/work/scenes/{SCENE_SLUG}/v{N}/
  scene.png
  SCENE.md
```

Use an auto-incremented `v{N}` if the scene folder already exists.

Create `SCENE.md`:

```markdown
# [Scene Title]

## Prompt
[User's original scene prompt]

## Characters
- [Character label]: [folder path]
- [Character label]: [folder path]

## References Loaded
- [Character label]: [exact image filenames loaded and why]

## Metric Constraints Applied
- [Height/scale/pose/contact constraints from ROLE.md]

## Preservation Checklist
- Face identity: [pass/issue]
- Clothing: [pass/issue]
- Body metrics and relative scale: [pass/issue]
- Scene prompt: [pass/issue]

## Notes
- [Known compromises, drift risks, or regeneration notes]
```

## Multi-Character Rules

- Keep one internal label per character throughout the prompt, such as `Character A`, `Character B`, or the character's folder name.
- Never describe one character using another character's images or metrics.
- When two characters have similar clothing, explicitly state the distinguishing features for each.
- For close contact scenes, specify which body parts touch and at what height.
- For depth staging, preserve scale with camera perspective: a shorter character in the foreground may look similar in image size, but their in-world height relationship must remain clear through foot placement, ground plane, and eye line.

## Reference Loading Rules

Use `AGENTS.md` as the image index. If it describes extra images, load them only when the scene needs that detail.

Examples:

- Scene asks for a rear view cloak clasp: load `turnaround_back.png` and the extra cloak detail image if listed.
- Scene asks for anger: load `expressions_grid.png`.
- Scene asks for a handshake between two front-facing characters: load each `turnaround_front.png` and each `ROLE.md`; add side views only if hands or profiles drift.
- Scene asks for a close-up dialogue shot: load each face anchor or head-turn grid; full-body references may be unnecessary if bodies are mostly off-frame, but ROLE.md still constrains scale and build.

## Conflict Handling

- If `AGENTS.md` and `ROLE.md` conflict on a body metric, treat `ROLE.md` as authoritative and mention the mismatch in `SCENE.md`.
- If `AGENTS.md` marks a known drift risk, proactively include a prompt guard for that area.
- If an image contradicts the fixed text documentation, prefer the latest documented character version unless the user says otherwise.
- If the requested scene would hide a key identity anchor, preserve what remains visible and document the limitation.

## Quality Bar

A successful result should look like the same saved characters performing a new scene, not new people inspired by the references. The user should be able to compare the scene against each character folder and see preserved face identity, outfit, body build, proportions, and role metrics.
