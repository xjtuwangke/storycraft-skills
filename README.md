# storycraft-skills

Creative-production skills for stories, characters, scenes, scripts, and visual
reference workflows.

This repository is the story and image-production split from the old mixed
`skills` repository. Its skills are intended for narrative work: designing
characters, preserving character identity, generating reference sheets, staging
scene images, and eventually supporting novel, screenplay, storyboard, and
worldbuilding workflows.

## Skills

| Skill | Purpose | Status |
| --- | --- | --- |
| `character-turnaround-generator` | Generate character preview, turnaround, expression, and head-turn reference sheets | active |
| `character-scene-composer` | Compose existing character folders into prompted scene images while preserving identity and proportions | active |

## character-turnaround-generator

Creates a complete character reference set from either:

- uploaded reference image(s), using image-to-image generation, or
- a detailed text description, using text-to-image for the preview and then
  image-to-image for the remaining outputs.

Expected outputs include:

- preview image
- front, side, and back turnaround views
- expression grid
- head-turn grid
- `ROLE.md`
- `AGENTS.md`

## character-scene-composer

Builds a scene image from one or more existing character folders. It reads the
character text guidance first, then progressively selects only the reference
images needed for the shot.

The skill preserves:

- face and identity anchors
- clothing and accessories
- body proportions and ROLE.md metrics
- relative scale between multiple characters
- scene prompt intent, pose, camera, lighting, and interaction

## Repository Layout

```text
character-turnaround-generator/
  SKILL.md
  evals/
character-scene-composer/
  SKILL.md
  evals/
```

`character-turnaround-generator.skill` is kept as a packaged skill artifact.

