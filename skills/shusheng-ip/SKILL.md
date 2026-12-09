---
name: shusheng-ip
description: Official all-scenario 3D brand visual generation skill for the 书生 IP across AI scientific research comms, product UI/UX, brand merchandising, marketing operations, and open-source developer community materials, using the bundled transparent PNG three-view turnaround sheets (assets/shusheng-front.png, assets/shusheng-side.png, assets/shusheng-back.png) or @shusheng_ip. Use whenever anyone asks to draw, generate, or design any 书生 IP visual, cut-out asset, research/paper figure, UI empty state, onboarding illustration, sticker, merch, poster, holiday greeting, or L1/L2/L3 costume variation across any AI workflow.
---
# shusheng-ip

Official all-scenario 3D visual generation guideline for the **书生** IP, centered on **modern AI and scientific research exploration** while preserving warm Eastern scholarly elegance. Built for scientific research communication, product UI/UX, brand design and merchandise, marketing operations, and open-source developer community workflows. This skill is platform-agnostic: it bundles the transparent PNG three-view turnaround sheets directly in `assets/` for use in any AI agent or image pipeline, and also supports automatic reference loading via `@shusheng_ip` when running in Gemini.

## Bundled Reference Assets

- `assets/shusheng-front.png` - Transparent PNG front turnaround view (primary facial, hairline, unified sky-blue hair ring and ribbon, robe, and proportion anchor)
- `assets/shusheng-side.png` - Transparent PNG left side turnaround view (head silhouette, ear shape, bun placement, unified sky-blue hair ring, sleeve cut)
- `assets/shusheng-back.png` - Transparent PNG back turnaround view (hair grooves, unified sky-blue hair ring and ribbon tails, rear robe structure)

## When to Use

- **Research and Academic Comms:** Model release key visuals, AI4S / scientific discovery illustrations, technical blog headers, paper figures, conference booth standees, and slide elements
- **Product and UI/UX:** Empty states, onboarding screens, loading/error illustrations, feature cards, and static keyframes for micro-animations
- **Brand and Merch:** Stickers, acrylic standees, enamel pins, tote bags, brand manuals, and co-branding assets
- **Marketing and Operations:** Campaign posters, social media covers, holiday greetings, banners, and L1/L2/L3 costume variations
- **Community and Ecosystem:** GitHub README illustrations, hackathon visuals, and developer event graphics

## Brand Character Pillars

### 1. Personality and Emotional Spectrum (No OOC)

- **Core persona:** Warm, intelligent, curious, restrained, combining modern scientific exploration with subtle Eastern scholarly poise.
- **Allowed expressions:** Focused curiosity, calm analytical thinking, gentle closed-mouth smile, subtle eureka/inspiration, polite greeting, calm encouragement.
- **Forbidden OOC expressions and gestures:** Never generate exaggerated meme faces (rolling eyes, sticking out tongue, wide-open roaring laugh, drooling), aggressive or provocative gestures, or overly childish/cloying poses.

### 2. Props and World-Building Aesthetic (Science-First)

- **Aesthetic formula:** Modern scientific and AI exploration x warm minimalist matte craft.
- **Primary approved props (default priority):** Minimalist frosted translucent sky-blue molecular or orbital sphere models, clean matte-silver research tablets (abstract wave graphics only, zero text), logo-free minimalist laptops, rounded glass beakers with soft sky-blue liquid, translucent holographic notebooks, minimal geometric data prisms, clean microscopes or lenses.
- **Secondary seasonal/cultural props (only when requested):** Warm ceramic teacups, matte red lanterns, mooncakes, or scrolls when specifically doing a holiday or cultural campaign.
- **Forbidden prop style:** No cheap cyberpunk neon clutter, heavy metallic mecha armor, gritty photoreal industrial machinery, or high-gloss cheap plastic toys.

### 3. Lighting and Scene Color Mood

- **Lighting:** Soft diffused studio lighting with subtle, clean rim light.
- **Scene palette (when a background is explicitly requested):** Favor airy, low-saturation palettes anchored in xuan-paper warm gray, soft off-white, and calm sky-blue (`#78B7F0`). Never use harsh horror shadows, overly dark high-contrast lighting, or garish neon backgrounds.

### 4. Brand Safety, Zero-Text Rule, and Positive Science

- **Strict zero-text rule:** Never generate any text, pseudo-Chinese characters, numbers, watermarks, or blurry logos anywhere in the scene, laptops, tablets, screens, books, or backgrounds. All typography is added later by designers.
- **Safe and positive research:** Keep lab and science scenes orderly, inspiring, and safe. Never depict explosions, black smoke, spilled chemicals, or chaotic/sloppy lab accidents.
- **Clean brand boundaries:** Never include competitor brand motifs, sensitive political/religious symbols, or realistic human photo composites that distort 书生's 3D matte proportions.

## Steps

1. Load the three-view turnaround reference images.

   - **Cross-platform / local AI agents (Claude, Cursor, Codex, Dify, ComfyUI, or any generic image workflow):** Attach or load all three bundled transparent PNG images from `assets/shusheng-front.png`, `assets/shusheng-side.png`, and `assets/shusheng-back.png` as character reference images.
   - **Gemini environment (when `@shusheng_ip` is available):** Call `asset_collection_tool_agent:get_collection` with `collection_id: "7b3dd47d-53ec-4b00-9b5a-c22b6f4b59c2"` (or look up `shusheng_ip` via `list_collections`) to retrieve the three turnaround reference IDs, and pass all three into `image_references`.

2. Match the channel preset and default output rules.

   Select the layout and framing preset based on the user's scenario:

   - **Transparent cut-out / sticker / merch / PPT element (Default):** `1:1` aspect ratio, true transparent PNG background (no backdrop, no floor shadow plane, no checkerboard), full body cleanly framed with generous safe margins so the top bun, ribbon tails, and boots are never cropped.
   - **Research / technical blog / slide banner:** `16:9` (or `1:1` transparent cut-out for flexible layout), calm scholarly-scientific tone, low-saturation neutral + sky-blue palette.
   - **Product UI (empty state / onboarding / card):** Clean transparent background (or ultra-light minimalist tone if requested), restrained pose amplitude, minimal props, ample negative space so the character never competes with UI copy.
   - **Poster / social cover:** `3:4` or `9:16`, place 书生 slightly lower-center or off-center to reserve clean negative space for headline typography, zero generated text.

3. Apply the Costume and Holiday Tier Rules (L1 / L2 / L3).

   Default to **L1** unless layered accessories (L2) or a full identity costume (L3) are explicitly requested:

   - **L1 - Light Handheld Prop Only (Default, ~70% of usage):** Keep the original cream-and-sky-blue cross-collar robe, waist belt, undersleeves, and boots 100% intact with no added wearables. Add only 1 focal handheld prop (prioritizing scientific/AI props such as a frosted sky-blue molecular/orbital sphere, minimalist tablet, logo-free laptop, or translucent holographic notebook).
   - **L2 - Original Robe Unchanged + Layered Accessories (Major holidays / campaigns, ~25%):** Keep the original warm cream (`#FDF3D7`) and sky-blue (`#78B7F0`) cross-collar robe, trim, and circular-buckle belt 100% unchanged in color and structure (NEVER recolor the robe itself). Layer only 1 to 2 lightweight outer items or accessories over the original robe (such as a short fur-trimmed vermilion shoulder capelet, scarf, conference lanyard, or mini side ornament), optionally paired with 1 handheld prop.
   - **L3 - Full Identity/Theme Costume (Strict <5%, major research / launches / co-branding only):** Allow a complete thematic outfit change only when a role or identity shift is needed (such as a crisp white scientist lab coat, aerospace/spacesuit, graduation gown, or co-branded outfit), while keeping the head, 2-head-tall chibi proportions, top hair bun, unified sky-blue hair ring and ribbon, single forehead hair lock, thick diagonal eyebrows, matte catchlight-free eyes, and matte 3D clay finish 100% locked, plus retaining about 10% brand sky-blue (`#78B7F0`) accent on the new outfit.

   ### Anti-Drift Costume Guardrails

   - **Never recolor the robe in L1 or L2:** Preserving the cream-and-sky-blue robe keeps instant brand recognition across thumbnails, slides, and posters.
   - **Avoid full head-covering hats:** Never use oversized hats that hide the top bun, sky-blue hair ring/ribbon, or single forehead hair lock. Use a mini side accessory beside the bun if a headpiece is truly needed.
   - **Max 1 to 2 props/accessories:** Keep hands clean and ensure the cross-collar robe and waist belt remain clearly visible beneath any L2 layering.

4. Build the consistency-locked generation prompt.

   Combine the requested scenario, pose, expression, props, costume tier (L1/L2/L3), and optional scene with these immutable character anchors. Always pass all three turnaround images as visual references.

   ### Immutable Character Anchors

   - **3D material and finish:** Stylized 3D Q-version chibi character render, smooth matte vinyl and soft clay finish, soft diffused studio lighting with subtle rim light, clean smooth geometry.
   - **No display stand or base:** The character stands freely on his own boots (or floats cleanly in dynamic poses). Never add any circular toy base, figurine pedestal, acrylic stand, or display platform under his feet.
   - **Matte eyes with zero catchlights:** Large almond-round eyes with smooth matte dark-brown vertical gradient irises, large dark pupils, and clean matte white sclera. Strictly NO white specular highlight dots, NO glossy catchlights, NO sparkling anime reflections in the eyes.
   - **Unified sky-blue hair ring and ribbon:** Dark slate-charcoal (`#353D4A`) sculpted hair swept cleanly back into a round top bun. Both the hair ring wrapped around the base of the bun and the two short fluttering ribbon tails on his right side MUST be the exact same unified sky-blue (`#78B7F0`), matching the robe trim. Never make the hair ring pale cyan or greenish-aqua.
   - **Single forehead hair lock (strictly one strand):** On the character's left forehead (viewer's right), there is **strictly ONE single, solid, smooth curved stray lock of hair** hugging the hairline. Never split it into two strands, never draw forked tips, and never add extra bangs.
   - **Proportions and face:** Strict 2-head-tall chibi proportion, oversized round head, prominent rounded ears, warm fair peach skin (`#FAD7BE`) with soft rosy blush on both cheeks, tiny rounded button nose, thick dark-brown diagonal eyebrows, warm intelligent demeanor.
   - **Default outfit (L1 and L2 base):** Warm cream (`#FDF3D7`) traditional Chinese cross-collar robe (left lapel over right lapel) with sky-blue (`#78B7F0`) trim on collar, cuffs, vertical front edge, and bottom hem; dark charcoal-brown (`#524646`) fitted undersleeves; layered sky-blue-edged waist sash with dark warm-brown center belt and circular front buckle; dark charcoal-brown trousers and short cloth boots.

   ### Portable Prompt Template (English)

   Use or adapt this structure for any image generation model:

   ```text
   A 3D stylized chibi character render of the exact Chinese scholar character (书生) from the three-view reference sheets, isolated on a true transparent background with generous safe margins [OR: placed in a clean, airy low-saturation <requested scene>]. Strict 2-head-tall chibi proportions, smooth matte vinyl and soft clay finish, soft diffused studio lighting with subtle rim light. Standing freely on his own boots with NO figurine stand, NO circular base, and NO pedestal under his feet. Dark slate-charcoal sculpted hair swept cleanly back into a top round bun wrapped with a unified sky-blue (#78B7F0) hair ring and matching sky-blue ribbon tails on his right side (the hair ring and ribbon tails must be the exact same sky-blue color, NOT pale cyan or greenish); on his left forehead (viewer's right) there is strictly ONE single solid smooth curved stray lock of hair hugging the hairline, NEVER split into two strands, NO forked hair tips, and NO extra bangs, with NO full hat covering the bun or forehead lock. Warm fair peach skin with soft rosy cheeks, tiny button nose, prominent rounded ears, thick dark-brown diagonal eyebrows, and large matte dark-brown gradient eyes with dark pupils and clean matte sclera, strictly NO white catchlights, NO specular highlight dots, and NO glossy eye reflections. Warm, intelligent, restrained scientific-explorer demeanor (no exaggerated cartoon expressions). Outfit (<L1 original cream-and-sky-blue robe untouched / L2 original cream-and-sky-blue robe 100% unchanged in color with layered festive shoulder capelet or scarf / L3 themed costume retaining a subtle sky-blue #78B7F0 accent>): <insert outfit details>. Pose, expression, and minimal matte/frosted scientific or brand props (max 1 to 2 items): <insert user pose, expression, and props>. Clean crisp edges, strictly NO text, NO pseudo-characters, NO logos, no background.
   ```

5. Self-audit consistency and handle follow-up edits.

   Before delivering any output, verify all ten checkpoints:

   - **No base:** No circular toy stand, pedestal, or platform under the boots
   - **Matte eyes:** Zero white specular catchlights or glossy highlight dots in the eyes
   - **Unified hair ring and ribbon:** Both bun hair ring and ribbon tails share exact sky-blue (`#78B7F0`), no cyan/green tint mismatch
   - **Single forehead hair lock:** Strictly one single smooth curved strand on the character's left forehead (viewer's right), never two or forked strands
   - **Silhouette intact:** Top hair bun and forehead lock are not hidden by a hat, and nothing is cropped at the canvas edge
   - **Brand robe integrity (L1/L2):** Original cream-and-sky-blue robe and belt remain completely unchanged in color under any L2 layering
   - **On-brand persona:** Warm, intelligent, restrained scientific-explorer expression (no OOC meme faces or unsafe/chaotic lab scenes)
   - **Zero text:** No text, pseudo-hanzi, or blurry logos anywhere in the image (including on laptops/tablets)
   - **Background:** True transparent background by default (unless a scene was explicitly requested)
   - **Angle check:** On 3/4 back or over-the-shoulder poses, verify the single forehead lock and ribbon side did not mirror-flip

   For iterative tweaks, always pass both the previous generated image and `assets/shusheng-front.png` (or the front reference from `@shusheng_ip`) as visual references so character identity never drifts across edits.

## Gotchas

- Never describe the character as a "collectible toy on a display stand" or "blind-box figurine on a base", as image models will automatically add a round plastic pedestal under his feet.
- Many 3D image models reflexively paint bright white specular dots into chibi eyes. Explicitly include "matte dark-brown eyes with strictly NO white catchlights and NO specular highlight dots" in every prompt.
- Image models often split the single forehead lock into two forked bangs or mirror-flip it on back-turn poses. Always verify against `assets/shusheng-front.png`.
- Keep the hair ring and ribbon tails strictly identical sky-blue (`#78B7F0`) so the hair ring does not drift back to pale cyan.
- In L2 prompts, explicitly state "keeping his original warm cream and sky-blue robe 100% unchanged in color" so the model layers accessories over the robe instead of recoloring the robe.
- Always pair visual reference images with the text anchors; relying on text alone causes proportional and facial drift.
- Never instruct the character to look closely inward/downward at a small prop held near his chest or nose; chibi eyes are large and close-set, so inward eye focus causes a cross-eyed look. Keep both pupils strictly parallel (looking forward or gazing in the same parallel direction).
