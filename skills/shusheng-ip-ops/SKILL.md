---
name: shusheng-ip-ops
description: Generate consistent 3D operational visuals and scene variations for the 书生 IP character using the bundled transparent PNG three-view turnaround sheets (assets/shusheng-front.png, assets/shusheng-side.png, assets/shusheng-back.png) or the @shusheng_ip asset library. Use whenever the user or operations team asks to draw, generate, or design a 书生 IP image, sticker, cut-out asset, poster visual, holiday greeting, seasonal costume variation (L1/L2/L3), avatar, banner, or scene pose for 书生 across any AI workflow.
---
# shusheng-ip-ops

Generate high-consistency 3D operational visuals for the 书生 IP across marketing, holiday, social media, and research/science use cases. This skill is platform-agnostic: it bundles the transparent PNG three-view turnaround sheets directly in `assets/` for use in any AI agent or image workflow, and also supports automatic reference loading via `@shusheng_ip` when running in Gemini.

## Bundled Reference Assets

- `assets/shusheng-front.png` - Transparent PNG front turnaround view (primary facial, hairline, unified sky-blue hair ring and ribbon, robe, and proportion anchor)
- `assets/shusheng-side.png` - Transparent PNG left side turnaround view (head silhouette, ear shape, bun placement, unified sky-blue hair ring, sleeve cut)
- `assets/shusheng-back.png` - Transparent PNG back turnaround view (hair grooves, unified sky-blue hair ring and ribbon tails, rear robe structure)

## When to Use

- Operations or brand teammates request a new pose, expression, prop, or scene featuring the 书生 IP
- Generating transparent cut-out character assets, stickers, PPT elements, avatars, social media covers, or holiday posters for 书生
- Creating L1, L2, or L3 holiday and seasonal costume variations while keeping IP identity strictly locked
- Iterating on an existing 书生 IP image while keeping proportions, facial features, hairline, and matte 3D finish unchanged

## Steps

1. Load the three-view turnaround reference images.

   - **Cross-platform / local AI agents (Claude, Cursor, Codex, Dify, ComfyUI, or any generic image workflow):** Attach or load all three bundled transparent PNG images from `assets/shusheng-front.png`, `assets/shusheng-side.png`, and `assets/shusheng-back.png` as character reference images.
   - **Gemini environment (when `@shusheng_ip` is available):** Call `asset_collection_tool_agent:get_collection` with `collection_id: "7b3dd47d-53ec-4b00-9b5a-c22b6f4b59c2"` (or look up `shusheng_ip` via `list_collections`) to retrieve the three turnaround reference IDs, and pass all three into `image_references`.

2. Parse the operational brief and select defaults.

   Extract the requested pose, expression, handheld props, holiday/costume tier, background, and aspect ratio. Apply these defaults whenever unspecified:

   - **Background (default: transparent cut-out):** Always output the character cleanly isolated on a true transparent PNG background (no scene, no studio backdrop, no floor shadow plane, no checkerboard). Only generate an environmental scene or colored backdrop when the user explicitly requests a scene, poster background, or setting.
   - **Aspect ratio:** Default to `1:1` for transparent cut-out assets, stickers, and avatars; use `3:4` for Xiaohongshu covers and vertical posters; use `16:9` for banners and presentation slides.
   - **Costume tier (default: L1):** Unless the user specifies L2 or L3 (or explicitly asks for a robe recolor or full outfit change), default to **L1** to maximize IP consistency.

3. Apply the Holiday and Costume Tier Rules (L1 / L2 / L3).

   Use the tier requested by operations (or infer the lowest tier that fulfills the brief):

   - **L1 - Light Accessories and Props (Default, 70% of daily ops):** Keep the original cream-and-sky-blue cross-collar robe, waist belt, undersleeves, and boots 100% intact. Add only 1 to 2 seasonal handheld props or light accessories (such as a lantern, mooncake, zongzi, red scarf, coffee cup, or holographic tablet).
   - **L2 - Silhouette-Locked Recolor or Layering (Major holidays / campaigns):** Strictly preserve the traditional cross-collar robe (left lapel over right lapel) and circular-buckle waist belt silhouette, but recolor the robe fabric or add subtle festive patterns or an outer cape/vest (for example, Spring Festival vermilion-red robe with subtle gold trim and a warm fur-trimmed cape).
   - **L3 - Full Theme Costume (Major launches / co-branding only):** Allow a complete thematic outfit change (such as a lab coat, spacesuit, graduation gown, or winter puffer), while keeping the head, 2-head-tall chibi proportions, top hair bun, unified sky-blue hair ring and ribbon, single forehead hair lock, thick diagonal eyebrows, matte catchlight-free eyes, and matte 3D clay finish 100% locked.

   ### Anti-Drift Costume Guardrails

   - **Avoid full head-covering hats:** Never put a large hat (like a full Santa hat, beanie, or helmet) that hides the top bun, sky-blue hair ring/ribbon, or single forehead hair lock. If a festive headpiece is required, use a mini accessory placed neatly beside the bun while keeping the bun silhouette and single forehead lock clearly visible.
   - **Max 1 to 2 props:** Limit handheld or worn festive items to 1 or 2 focal props so hands stay clean and the cross-collar robe and waist belt remain unobstructed.
   - **70-20-10 color balance:** Keep the festive theme color around 70%, anchor the matte refinement with warm cream or dark brown neutrals around 20%, and retain about 10% brand sky-blue (`#78B7F0`, via unified sky-blue hair ring/ribbon, trim, jade pendant, or small accent) so the character always reads as 书生.

4. Build the consistency-locked generation prompt.

   Combine the user's requested pose, expression, props, costume tier (L1/L2/L3), and optional scene with the immutable 书生 identity anchors below. Pass all three turnaround images as visual references.

   ### Immutable Character Anchors

   - **3D material and finish:** Stylized 3D Q-version chibi character render, smooth matte vinyl and soft clay finish, soft diffused studio lighting with subtle rim light, clean smooth geometry.
   - **No display stand or base:** The character stands freely on his own boots (or floats cleanly in dynamic poses). Never add any circular toy base, figurine pedestal, acrylic stand, or display platform under his feet.
   - **Matte eyes with zero catchlights:** Large almond-round eyes with smooth matte dark-brown vertical gradient irises, large dark pupils, and clean matte white sclera. Strictly NO white specular highlight dots, NO glossy catchlights, NO sparkling anime reflections in the eyes.
   - **Unified sky-blue hair ring and ribbon:** Dark slate-charcoal (`#353D4A`) sculpted hair swept cleanly back into a round top bun. Both the hair ring wrapped around the base of the bun and the two short fluttering ribbon tails on his right side MUST be the exact same unified sky-blue (`#78B7F0`), matching the robe trim. Never make the hair ring pale cyan or greenish-aqua.
   - **Single forehead hair lock (strictly one strand):** On the character's left forehead (viewer's right), there is **strictly ONE single, solid, smooth curved stray lock of hair** hugging the hairline. Never split it into two strands, never draw forked tips, and never add extra bangs.
   - **Proportions and face:** Strict 2-head-tall chibi proportion, oversized round head, prominent rounded ears, warm fair peach skin (`#FAD7BE`) with soft rosy blush on both cheeks, tiny rounded button nose, thick dark-brown diagonal eyebrows, expressive friendly demeanor matching the requested scene.
   - **Default outfit (L1):** Warm cream (`#FDF3D7`) traditional Chinese cross-collar robe (left lapel over right lapel) with sky-blue (`#78B7F0`) trim on collar, cuffs, vertical front edge, and bottom hem; dark charcoal-brown (`#524646`) fitted undersleeves; layered sky-blue-edged waist sash with dark warm-brown center belt and circular front buckle; dark charcoal-brown trousers and short cloth boots.

   ### Portable Prompt Template (English)

   Use or adapt this structure for any image generation model:

   ```text
   A 3D stylized chibi character render of the exact Chinese scholar character (书生) from the three-view reference sheets, isolated on a true transparent background [OR: placed in <requested scene>]. Strict 2-head-tall chibi proportions, smooth matte vinyl and soft clay finish, soft diffused lighting with subtle rim light. Standing freely on his own boots with NO figurine stand, NO circular base, and NO pedestal under his feet. Dark slate-charcoal sculpted hair swept cleanly back into a top round bun wrapped with a unified sky-blue (#78B7F0) hair ring and matching sky-blue ribbon tails on his right side (the hair ring and ribbon tails must be the exact same sky-blue color, NOT pale cyan or greenish); on his left forehead (viewer's right) there is strictly ONE single solid smooth curved stray lock of hair hugging the hairline, NEVER split into two strands, NO forked hair tips, and NO extra bangs, with NO full hat covering the bun or forehead lock. Warm fair peach skin with soft rosy cheeks, tiny button nose, prominent rounded ears, thick dark-brown diagonal eyebrows, and large matte dark-brown gradient eyes with dark pupils and clean matte sclera, strictly NO white catchlights, NO specular highlight dots, and NO glossy eye reflections. Outfit (<L1 default robe / L2 recolored cross-collar robe / L3 themed costume retaining a subtle sky-blue #78B7F0 accent>): <insert outfit details>. Pose, expression, and props (max 1 to 2 props): <insert user pose, expression, and props>. Clean crisp edges, no text, no background.
   ```

5. Self-audit consistency and handle follow-up edits.

   Before delivering the output, verify all eight checkpoints against the turnaround references:

   - **No base:** No circular toy stand, pedestal, or platform under the boots
   - **Matte eyes:** Zero white specular catchlights or glossy highlight dots in the eyes
   - **Unified hair ring and ribbon:** Both the bun hair ring and ribbon tails share the exact same sky-blue (`#78B7F0`), with zero greenish/cyan tint mismatch
   - **Single forehead hair lock:** Strictly one single smooth curved strand on the character's left forehead (viewer's right), never two or forked strands
   - **Silhouette intact:** Top hair bun and forehead lock are not hidden by an oversized hat
   - **Background:** True transparent background by default (unless a scene was explicitly requested)
   - **Brand anchor:** Subtle sky-blue (`#78B7F0`) accent retained even in L2/L3 holiday variations
   - **Clean props:** At most 1 to 2 focal props with clean five-fingered hands

   For iterative tweaks (changing pose, expression, or props), always pass both the previous generated image and `assets/shusheng-front.png` (or the front reference from `@shusheng_ip`) as visual references so character identity never drifts across edits.

## Gotchas

- Never describe the character as a "collectible toy on a display stand" or "blind-box figurine on a base", as image models will automatically add a round plastic pedestal under his feet.
- Many 3D image models reflexively paint bright white specular dots into chibi eyes. Explicitly include "matte dark-brown eyes with strictly NO white catchlights and NO specular highlight dots" in every prompt.
- Image models often split the single forehead lock into two forked bangs. Always explicitly specify "strictly ONE single solid smooth curved stray lock on his left forehead, never split into two strands" and verify against `assets/shusheng-front.png`.
- Keep the hair ring and ribbon tails strictly identical sky-blue (`#78B7F0`) so the hair ring does not drift back to pale cyan.
- Avoid full head-covering holiday hats; they erase the character's signature top bun and hairline silhouette.
- Always pair visual reference images with the text anchors; relying on text alone causes proportional and facial drift.
