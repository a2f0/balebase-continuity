---
name: image-fidelity
description: Generate, review, import, and frame photorealistic portraits, equipment photos, and job-site photos for balebase-continuity, then re-render genesis. Use when `bun run images` reports any image that is not current, or when a portrait looks illustrated or off-canon, or a photo shows a real brand, garbled text, people, or an off-canon subject.
---

# Image fidelity

Canon drives three kinds of photographs, all checked by `bun run images`:

- **Portraits** (`assets/portraits/<person>.jpg`, from `canon/people/`):
  profile photos and 512 px circular avatars in `genesis/avatars/`.
- **Equipment photos** (`assets/photos/<item>.jpg`, from `canon/equipment.ts`):
  inventory photos copied to `genesis/photos/`.
- **Site photos** (`assets/photos/<issue>.jpg`, from `canon/work.ts`): job-site
  issue attachments copied to `genesis/photos/`.

`docs/images.md` documents the commands; this skill is the procedure and review
bar.

## Ground rules

- Fictional subjects only. Never import a photo of a real person, never name or
  use a real person as a reference, and never depict real brands, logos, or
  trademarks.
- Canon owns the prompt. Pass the output of `bun run images prompt <id>`
  verbatim. To change a subject, edit `appearance.description` in
  `canon/people/` (keep ages out; prompts derive an age band from `birthDate`),
  `photo` in `canon/equipment.ts` or `canon/work.ts`, or shared direction in
  `src/images/prompt.ts`. Any edit marks affected images `stale`; regenerate
  them in the same change.
- Generate only after canon is final: an image made from an older prompt is
  `stale` on import and must be regenerated.
- Never edit `genesis/` by hand. Commit the images, their sidecars, any canon
  or prompt change, and the re-rendered `genesis/` together.
- Images add to git history (about 350 KB each); replace one only to fix a
  real problem.

## 1. Pick targets

Run `bun run images` (or `bun run images status`). Target every image the user
named, or every image that is `missing`, `stale`, `edited`, or `unrecorded`,
plus any `current` image that fails the review in step 3.

## 2. Generate

Generate one candidate per target using the first route available (at most
three concurrent runs):

- **Codex:** call the built-in `image_gen` tool once per target with the prompt
  verbatim, then take the file from `$CODEX_HOME/generated_images/`. Import
  with `--model codex-image-gen`.
- **Antigravity (`agy` / Antigravity App):** delegate to the built-in
  `image-generator` subagent (`generate_image`) with the prompt verbatim and
  matching aspect ratio (`2:3` portraits, `3:2` equipment, `4:3` site photos),
  then import with `--model antigravity-image-gen`.
- **Claude Code, or any harness with the Codex CLI on `PATH`:** delegate the
  tool call to Codex, which needs no API key when signed in to ChatGPT:

  ```sh
  id=jordan-avery
  out="$(mktemp -d)"
  prompt="$(bun run --silent images prompt "$id")"
  codex exec --skip-git-repo-check --sandbox workspace-write \
    -c model_reasoning_effort='"low"' -C "$out" \
    "Call your built-in image_gen tool once with the prompt below, verbatim. Copy the generated image from \$CODEX_HOME/generated_images into the current directory as $id.png and print its absolute path. Do nothing else.

  Prompt:
  $prompt" >"$out/codex.log" 2>&1
  ls "$out"
  ```

  `$out/codex.log` explains a missing image. Import with
  `--model codex-image-gen`.
- **`OPENAI_API_KEY` is set:** call the OpenAI Images API with the verbatim
  prompt from `bun run --silent images prompt <id>`, save the image locally,
  review it, and import with `--model <api-model>`.
- **None of these:** print the prompt (`bun run images prompt <id>`), ask the
  user to make the image in ChatGPT, and import the file they provide with
  `--model chatgpt`.

## 3. Review

Inspect every candidate at full size (`Read` in Claude Code, `view_image` in
Codex, or `read_file` in Antigravity). On equipment and site photos, zoom into
every label.

### Portraits

Reject a portrait for any of the following:

- **Realism:** looks illustrated, painted, 3D-rendered, waxy, or airbrushed
  with uniformly smooth skin or glossy synthetic sheen; lacks pores, fine lines
  fitting the age band, separate hair strands, or a catchlight in each eye; or
  has defects (mismatched eyes, warped ears or teeth, asymmetric glasses,
  melted jewelry, hairline seam, garbled collar).
- **Canon:** apparent age does not fit the prompt's age band; skin tone, hair,
  eyes, facial hair, glasses, jewelry, expression, or clothing disagrees with
  `appearance`; resembles another canon person or any recognizable real person.
- **Badge framing:** not facing the camera with eyes open, cuts off the head or
  tops of both shoulders, uneven light, wrong backdrop (must be plain light
  gray-blue), or includes text, logos, watermarks, props, or hands.

### Equipment and site photos

Reject an equipment or site photo for any of the following:

- **Realism:** looks rendered, illustrated, or composited rather than
  photographed (no wear, perfect symmetry, impossible reflections, plastic
  textures), or shows an electrical scene a technician would call implausible.
- **Brands and text:** shows any real brand, logo, or trademarked symbol (a
  logo key on a keyboard counts), any legible text other than the canon make
  and serial number, or a garbled or wrong serial.
- **Canon match:** wrong device type, color, or setting, or an issue photo that
  does not show the defect its title describes (corroded terminal, missing
  labels, receptacle without test buttons).
- **People:** shows any person, face, or hand.

### Retries

Regenerate a rejected image. If the same defect comes back twice, fix its cause
in canon (`appearance.description` or `photo` direction) or
`src/images/prompt.ts` instead of rerolling (for example, specifying plain
keyboard keys with no logo key). After four failed attempts on one target, stop
and report the problem rather than accepting a weak image.

## 4. Import

```sh
bun run images import <id> <file> --model <model> --on <YYYY-MM-DD>
```

Set `--model` to whatever made the image (for example `codex-image-gen`,
`antigravity-image-gen`, or `chatgpt`) and `--on` to the date it was made. The
import writes a JPEG with its long edge at most 1536 px and records the prompt
and image hashes in `<id>.json`, preserving any existing `framing`.

## 5. Frame portraits

Portraits require hand-set `framing` in `assets/portraits/<id>.json` as
fractions of the image width and height: `height` runs from chin to top of hair
and `cx`, `cy` mark its center. Equipment and site photos carry no framing.

```json
"framing": { "cx": 0.5, "cy": 0.38, "height": 0.52 }
```

Run `bun run genesis` and inspect `genesis/avatars/<id>.jpg` inside a circle,
the way Balebase displays it: a tight head-and-shoulders crop that cuts off
neither the hair nor the chin. Adjust and re-render until it fits.

## 6. Re-render, check, and report

```sh
bun run genesis
bun run images
bun run check
```

Confirm every target is `current` and `bun run check` passes. Report each
changed image with the route and model used, rejected attempts and why, and any
canon or prompt change.
