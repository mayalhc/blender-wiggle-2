# Welcome to the Wiggle 2: RTX Edition Wiki

*  "The Most Versatile Physics Solution for Rigs of All Kinds.
*  "While optimized for high-density hair, Wiggle 2: RTX Edition is a universal physics engine designed for any bone-based setup. 
*  From complex character tails and dynamic clothing to subtle accessory vibrations, it brings lifelike, procedural movement to every part of your rig.

<video width="100%" controls>
  <source src="assets/blender_ppr2ap3Es5.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*  Wiggle 2: RTX Edition is a professional physics solution engineered to bring dynamic, 
*  lifelike movement to massive hair setups. Optimized for high-end character production, 
*  it serves as a critical pillar in the modern grooming pipeline, especially when paired with GroomForge PRO.

---

## 🆕 What's New in v2.4.1

Baking, explained end to end. The add-on itself is unchanged; the guide now covers every way a bake can come out wrong, and how to get it right the first time.

*   **New: Bake checklist.** Six checks to run before **Bake Result C**, so the result always contains the physics. See [Step 7](#step-7-loop-physics-and-final-bake).
*   **New: Baking again.** The four steps that make a second bake, or an Overwrite bake, come out the same as the first.
*   **New: Exporting to a game engine.** The FBX settings that deliver the baked result as one clean take.
*   **New: Bake troubleshooting.** Every symptom and every message, with what to do about it.
*   **Corrected: Loop Physics** works during playback only; it does not change what Bake Result C records.
*   **Corrected: Disk cache.** Clear the manual cache after changing a setting, or a bake reproduces the old motion.

**Reference — Gunvaldis Urtāns:** The September update this release builds on was provided by Gunvaldis Urtāns (September 23 messages): the revised build with the **Auto Reset on Rewind** option, plus the fix so **Layer Weight no longer keyframes itself while Auto Key is on**. Both are fully incorporated in this release. Thank you!

---

## ✨ Why RTX Edition?
Experience next-level features that go far beyond the standard Wiggle 2. The RTX Edition is built for professional stability and complex multi-layered setups.

*   **Universal Bone Physics**: Not just for hair. Optimized for **Tails, Clothing, Capes, and any bone-based rig** requiring organic secondary motion.
*   **Modern API Support**: Fully compatible with Blender 4.2 LTS, 5.0, and 5.1+ environments.
*   **Layered Physics System**: A revolutionary system allowing independent physics control for different rig sections (layers) within a single armature.
*   **Advanced Keyframe & Sim Baking**: High-fidelity conversion of simulation data into animation keyframes, ensuring 100% match between Blender and Game Engines.
*   **High-Density Optimization**: Delivers smooth, lag-free viewport performance even with complex rigs involving tens of thousands of bones.

---

## 🚀 Key Synergy: The Master's Workflow
The ultimate character production pipeline is achieved through the seamless integration of these two powerful tools:

*   [**GroomForge PRO**](https://github.io): The industry's most advanced tool for precision creation, UV packing, and Groom Exporting for Unreal Engine 5.
*   **Wiggle 2 RTX**: Adds the final layer of life. It applies high-speed layered physics to GroomForge-generated rigs and provides seamless baking, optimized specifically for **UE5 MetaHuman** pipelines.

Together, they form a "Zero-Waste" ecosystem—from initial strand creation to the final physics-baked export.

---

## 📖 User Guide: Wiggle 2 Physics v2.4.1

### Step 1: Initializing your Physics Stack
To begin using Wiggle 2 RTX, you must first define your animation and simulation layers. The system will not calculate physics until these layers are initialized.

<video width="100%" controls>
  <source src="assets/blender_mV2e3Pqf7z.mp4" type="video/mp4">
</video>
---

#### Critical Prerequisite: Push Down Action
!!! tip
       Before adding layers, your base animation must be pushed down into the NLA (Non-Linear Animation) stack.
       Requirement: The system identifies the "Base_Anim" layer by looking at the pushed-down action strips in the NLA Editor.
       How-to: Select your armature > Go to the NLA Editor > Click the 'Push Down' button on your active action.

![NLA Push Down Guide](assets/image 1.png)

#### Layer Setup
*   Add Base Layer: Click the + button to add your Base_Anim layer.
*   Add Sim Layer: Add one or more Sim_Layers where the RTX physics engine lives.

!!! note
       Layers are required for baking. With an empty Sim Mix Layers list, **Bake Result C** records no physics. Add the Base layer first, then at least one Sim layer.

<video width="100%" controls>
  <source src="assets/blender_yPncVZCJMz.mp4" type="video/mp4">
</video>

---

## 🛠️ Step 2: Stability and Safety Guards

### 1) Use Individual Limits
![Use Individual Limits](assets/limit.png)


*   Toggle: Switches between per-bone individual limits and global settings.
*   Total Limit: Sets the maximum allowed rotation. Higher values allow larger motion; lower values (e.g., 30-60°) prevent mesh clipping.
*   **v2.2.6 fix**: Total Limit now holds correctly at every **Quality** level. Previously, raising Quality could let the bone swing far past the number you set (e.g. 10° behaving like 90°) — that's fixed, so you can safely raise Quality for smoother motion without your limit breaking.
*   **v2.2.9 fix (Blender 5.2)**: Total Limit could show a broken, unreadable field instead of a number right after enabling the addon. That's fixed — if you still ever see this, use Blender's "Reload Scripts" once.
*   **Individual Limits (X / Z)**: Instead of one cone-shaped Total Limit, this lets you set separate up-down (X) and left-right (Z) ranges — useful for things like eyelids or fins that should only move in one plane.

<video width="100%" controls>
  <source src="assets/blender_oJBmdVyU4K.mp4" type="video/mp4">
</video>

---

## 🚀 Step 3: Sim Mix Layers Unified Workflow
This core feature handles keyframes (animation) and simulation (physics) as a single unified data flow.

![Sim Mix Layers UI](assets/image.png)

*   **Layer Weight (%)**: Cross-fades this layer against everything below it (0% = fully hidden, 100% = fully replaces what's below). **v2.2.9 fix**: dragging this to 0% used to make the Influence value shown in the NLA editor visibly freeze instead of reaching 0 — it now updates correctly at every step down to 0%. **v2.2.9 fix**: if a strip is left open for editing in NLA Tweak Mode (e.g. from double-clicking it in the NLA editor), this panel now shows a clear warning with a one-click button to exit Tweak Mode and restore Layer Weight — previously it would just silently stop doing anything with no explanation.
*   **Bake Result C (Composite Bake)**: Merges keyframes and simulation into a single keyframe track while preserving the exact layer mix weights. **As of v2.2.8, the Bake Result C button and all its settings (Preroll/Overwrite/NLA) live under Global Utilities → Bake, below Loop Physics** — not in this panel. This is still the **only** bake control in the addon; see Step 7 below for the full bake workflow.
*   **v2.2.8 fix**: Bake Result C now captures **every bone in the armature**, not just wiggle-enabled ones. Previously a "combined" bake silently skipped anything Base alone was driving (torso, limbs, etc.), so the result wasn't actually self-contained — it only looked that way until you removed Base.
*   **Non-default behavior**: By default, baking creates a **new Sim layer** (named "Bake", "Bake 2", ...) with its own new action, added to the Sim Mix Layers list and auto-selected — non-destructive to your existing layers, so you can bake the same range again and keep earlier results. Before baking again, follow **Baking again** in Step 7 — earlier Bake layers stay active until you mute them. Turning on **Overwrite Current Action** (Step 7) changes this: with a Sim layer selected in this list, baking writes directly into that layer's own action instead of creating a new one.
*   **Fixed (v2.2.7)**: the baked result now always reads the true combined Base+Sim pose at every frame before writing any keyframes, so it always matches exactly what you see in the viewport before baking.
*   **Non-destructive workflow**: Keeps `Base_Anim` (and every existing Sim layer) untouched while cleanly extracting only the simulated result into its own layer (unless Overwrite is on — see above).
*   **Game-engine friendly**: Flattens the animation so Unity/Unreal playback matches the Blender viewport 100%.

<video width="100%" controls>
  <source src="assets/blender_K4ijchgKlX.mp4" type="video/mp4">
</video>

---

## 🛡️ Step 4: Wiggle Safety Guard (Adaptive Safety, Self Collision & Lattice)

![Safety Guard UI](assets/image 2.png)

This panel is a "safety net" that prevents uncontrolled behavior such as explosions or infinite jitter during simulation. It now bundles three separate tools:

### 1) Adaptive Safety
1. **Adaptive Safety**: Detects abnormal velocity / excessive energy buildup and applies real-time damping to stabilize.
2. **Sensitivity (e.g., 5.00)**: Higher values react more aggressively to small vibrations.
3. **Rotation Threshold (deg/s)**: New in this update. Works alongside Sensitivity, but watches for *spinning* speed instead of position. If a bone starts spinning faster than this value (degrees per second), the guard damps it down before it explodes. Lower the value if you still see fast "whipping" motion after enabling Adaptive Safety.
4. **Note**: This feature is currently closer to an experimental stage. If motion becomes too stiff, turn it off or lower Sensitivity.

### 2) Self Collision (New)
*   **Self Collision (this object)**: Turn this on per-armature to let a rig's own wiggle bones push each other apart instead of passing through themselves. Great for thick tails, bundled hair strands, or overlapping skirt panels. Off by default because it costs extra performance — only enable it where you actually see clipping.
*   **Margin**: Extra buffer distance added on top of each bone's own Radius setting (found in Tail Settings) before bones are pushed apart. Raise this slightly if bones still visibly touch.

### 3) Horizontal Lattice Stabilizer
*   **Horizontal Lattice Stabilizer**: Enable this to link same-depth bones across neighboring chains (for example, the 3rd bone of every strand in a skirt or hair bunch). This keeps a group of dangling chains moving together as a coherent shape instead of flailing independently.
*   **Lattice Stiffness**: How strongly linked bones pull back toward each other. Higher = tighter, more uniform grouping.
*   **Stretch Tolerance**: How much the lattice link can stretch before it starts correcting. Raise this if you see popping/snapping between linked bones; lower it for a tighter group.
*   **Show Lattice Guide**: Draws the connecting lines in the viewport so you can see which bones are linked.
*   **Active Bone is Lattice Collider**: Mark the currently selected bone as a solid obstacle that other lattice-linked bones should avoid, with an adjustable Radius.
*   **Tip**: This stabilizer runs in real time in the viewport (independent of the frame-by-frame simulation clock), so it reacts immediately as you scrub or drag — it's meant purely as a visual/interactive stabilizer for grouped strands, not as part of the baked physics result.

---

## ⚙️ Step 5: Tail & Head Settings (RTX Optimization Core)

![Tail Settings UI](assets/image 3.png)

The most frequently used core settings area, with many stability improvements in v2.2.6.

1. **Physics parameters**: Mass, Stiff, Stretch, Damp, and Gravity, same as before — improved recovery behavior so stretched bones snap back more predictably.
2. **Freeze this bone side (Mute)**: New Mute icon next to "Tail Settings" and "Head Settings" in the panel header. Toggling it pauses physics for just that side of the bone (it snaps back to follow the animated rest pose) without disabling the whole bone or object — handy for troubleshooting a single misbehaving bone without losing your other settings.
3. **Stiff / Damp Root-Tip Distribution**: Click the small curve icon next to Stiff or Damp to reveal **Root** and **Tip** sliders. This tapers the value along the whole chain below the selected bone (e.g. stiffer near the root, looser at the tip) instead of one flat value for every bone. Dragging Root/Tip now updates the whole chain live as you type.
4. **Wind**: Assign any Blender Force Field object to the Wind slot. As of v2.2.6 this also works correctly on **Head Settings** (previously head-side wind was silently ignored). Three field types are supported:
   *   **Wind**: A steady directional push.
   *   **Turbulence**: Chaotic, randomized motion — good for flags, leaves, loose hair.
   *   **Vortex**: Swirling motion around the field object — good for magical/energy effects or hair caught in a draft.
5. **Collisions**: Choose a collision source next to "Collisions":
   *   **Object**: Collide against a real mesh object.
   *   **Collection**: Collide against every mesh in a Collection at once.
   *   **Sphere / Box / Cylinder / Capsule** (New): Collide against a simple procedural shape instead of a mesh. Just pick any object (an Empty works great) and its own scale defines the size of the shape — no need to model actual collision geometry. Capsule is recommended for limbs, tails, and fingers.
6. **Radius / Friction / Bounce / Sticky**: Fine-tune how the bone reacts on contact. **Bounce** now actually reflects the bone off the surface (previously it had no effect) — 0 means it just stops on contact, higher values make it spring off.
7. **Chain**: Reduces "tip energy buildup" so the far end of long chains doesn't build up excess energy and explode outward.

---

## ⚡ Step 6: Global Utilities

### Quick Presets (One-click Presets)
Applies optimized baseline values for common scenarios: **Jelly / Hair / Heavy / Cloth / Spring / Antenna**.
*   **Tip**: Apply a preset first, then fine-tune in Tail Settings.

<video width="100%" controls>
  <source src="assets/blender_8HdT3mHN1b.mp4" type="video/mp4">
</video>

### Collision Guide Options
*   **Collision Shape**: Box / Cylinder / Capsule (recommended).
*   **Visual Guide**: View collision volume as a viewport wireframe guide.
*   **Interaction**: Adjust Radius / Friction / Bounce / Sticky.
*   **Collisions**: Set targets by Object or Collection.

<video width="100%" controls>
  <source src="assets/blender_zAh4yUSDHu.mp4" type="video/mp4">
</video>

---

## 🔄 Step 7: Loop Physics and Final Bake

![Bake System UI](assets/image 7.png)

> **Location**: **Global Utilities → Bake**. Loop Physics is at the top of that panel and everything else is below it. There is one button that makes keyframes: **Bake Result C**. **Bake to Disk Cache** (further down) does not make keyframes — it only makes scrubbing faster.

### ✅ Before you press Bake Result C

**Bake Result C says "Bake Complete" even when it recorded no physics at all.** Almost every "my bake has no wiggle" report is one of the six items below, so check them in this order every time:

1. **The armature is the active object.** Click it in the viewport or Outliner. If a mesh, an empty or nothing is active, the button does nothing and shows no message.
2. **Physics is switched on** (top of the **Wiggle 2 Physics** panel):
    *   The scene switch is on. If the panel says **Scene Muted.**, nothing is simulated.
    *   The armature icon is not crossed out (not muted).
    *   The **Freeze** icon next to it is off. The label must read `Object: <name>`, not **Frozen (Baked)**.
3. **Sim Mix Layers is not empty.** Add at least the Base layer (Step 1). Baking with an empty list records no physics, and the new layer becomes the Base layer.
4. **At least one bone has Tail Settings or Head Settings turned on** and is not muted.
5. **Start and End are the range you want.** Bake Result C always uses the timeline **Start / End** fields — not the preview range, and not the length of your action.
6. **The disk cache is fresh.** If **Use Cache During Playback** is on and you changed any physics setting after caching, press **Clear Cache** first (or set Preroll to 1 or more). **Auto Cache** clears itself when you change a setting; the manual cache does not, and a stale cache is baked exactly as it was saved.

After the bake, a quick check: select a wiggle bone and look at its rotation in the Graph Editor or Dope Sheet. Moving curves mean the physics was recorded. A flat line means one of the six items above was missed — go back, fix it, and bake again.

### Settings

*   **Loop Physics**: Keeps the physics running smoothly through the seam when the timeline loops **during playback**. It does not change what Bake Result C records. For a clean seam in a looping cycle, bake a range that covers the cycle two or three times and use the middle one.
*   **Preroll**: Extra frames simulated *before* Start (typically 10–30), so the physics has already settled when your animation begins instead of starting from a stiff pose. The disk cache is ignored while a Preroll bake runs, so the result always reflects your current settings.
*   **Overwrite Current Action**: Off (default) — every bake adds a **new layer** (Bake, Bake 2, …) with its own action and leaves everything else untouched. On — the bake replaces the keys of the Sim layer that is **selected** in the Sim Mix Layers list. That layer is switched off automatically while it records.
    *   Select a previous **Bake** layer before using it. If the Base layer is selected, Overwrite is ignored and a new layer is created.
    *   Do not select the Sim layer you use for live physics. After an Overwrite bake that layer *is* the baked result, and its Sim Mix goes to 0.
*   **Current Action to NLA**: Archives the armature's current active action as an NLA track (WGL_PrevAction) before baking. Not needed if you already pushed your animation down (Step 1). Not available while Overwrite is on.
*   **Smart Bake**: Keys only the bones that have physics (Tail/Head on, not muted). Every other bone keeps playing from the Base layer, so **keep Base on**. The action is smaller; the wiggle is identical. With no physics bone it shows "Smart Bake: no active wiggle bones to bake."
*   **Bake Result C**: Runs the bake. Without Smart Bake it keys **every bone** in the armature, so the result is a complete, self-contained action — see Step 3.

### While it runs

*   The Bake panel shows a progress bar and the status bar shows the frame being simulated. The bake works in small steps, so Blender keeps redrawing.
*   Clicks and timeline scrubbing are ignored until it finishes. Do not try to work in the scene meanwhile.
*   Press **Esc** to cancel while it is simulating (the Preroll and frame steps). Nothing is left behind: the layer it was creating is removed, your layers are restored and the playhead returns to where it was.
*   The last step, **writing keyframes**, is short and cannot be cancelled.
*   The playhead returns to the frame you were on when it finishes.

### After the bake

*   **Freeze turns on automatically** and the panel shows **Frozen (Baked)**. The live physics is paused and the armature plays the Base layer plus your new Bake layer, which matches what you saw while baking exactly.
*   The keys live in the new layer's action (named in the message, e.g. `Bake Complete into 'Act_Sim_Bake'`) and play through the NLA. The armature's own active action is empty afterwards — this is normal, do not look for the keys there.
*   To see live physics again, turn Freeze off **and** mute the Sim layers (checkbox at the left of each layer). If a Sim layer stays on, the live physics runs on top of the baked result and the motion is added twice.

### Exporting to a game engine

*   Leave **Freeze on** and export with the same Start / End range you baked.
*   In Blender's FBX exporter, under **Bake Animation**, turn **All Actions** and **NLA Strips** off. The file then contains one clean take with the final result.
*   If those two stay on, the file contains several takes: your original Base action, the empty Sim layer action, and the baked action (named after the bake, e.g. `Act_Sim_Bake`). Only the baked one has the wiggle. Playing a different take in Unreal or Unity looks exactly like "the bake did not work".

### Baking again

Each press of Bake Result C adds a new layer; nothing earlier is lost. Before you bake a second time:

1. Turn **Freeze off**.
2. **Mute the earlier Bake layers** (checkbox at the left of the layer). Otherwise the new bake simulates on top of the old one and the wiggle is added twice.
3. Press **HARD RESET** (Global Utilities) so the physics starts from a clean state. Despite its name it only resets the physics state — your layers and keyframes are not touched.
4. Press **Bake Result C**.

To replace one bake instead of adding another: select that Bake layer, turn on **Overwrite Current Action**, do steps 1 and 3, then bake.

If you skip step 3, the second bake can start from the leftover motion of the first one and look different every time.

### Disk Point Cache

For long or heavy simulations, scrubbing the timeline normally forces Wiggle 2 to re-simulate from the start every time you jump backward. The **Disk Point Cache** box saves each frame once and loads it afterwards.

*   **Bake to Disk Cache**: Simulates the Start–End range once and saves every frame to disk. It first deletes everything in the cache folder, and when it finishes it turns **Use Cache During Playback** on. **Esc** stops it and keeps the frames saved so far. It is not available while the scene is muted.
*   **Use Cache During Playback**: Scrubbing and playback load the saved frames instead of simulating.
*   **Clear Cache**: Deletes the saved frames. Do this after changing any physics setting — the manual cache does not notice changes (Auto Cache does).
*   **Directory**: Where the files go. The default is a folder next to your `.blend` file. An unsaved file uses a temporary folder and the panel says so — save the file first.
*   The panel shows how many frames are cached. **No frames cached yet** means the cache is empty.
*   The cache does not produce keyframes. To get keyframes, use Bake Result C.

### 🛠️ Bake troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| Nothing happens when I press Bake Result C | The active object is not the armature | Click the armature, then press it again |
| "Bake Complete", but the result has no wiggle | Scene muted, armature muted, Freeze on, no layers, or no bone with Tail/Head on | Go through the checklist above, then bake again. If the list was empty, undo (Ctrl+Z), set up the layers (Step 1) and bake again |
| The bake looks like my old settings | A stale disk cache was baked | **Clear Cache** (or set Preroll to 1+) and bake again |
| The second bake is doubled, bigger or different each time | Earlier Bake layers are still on, or the physics started from leftover motion | Follow **Baking again** above |
| After baking, turning Freeze off makes the motion doubled | A Sim layer is still adding live physics on top of the bake | Mute the Sim layers, or keep Freeze on |
| The physics stopped working after the bake | Freeze turns on after every bake | Expected. Turn Freeze off (and mute the Sim layers) for live physics |
| The Dope Sheet is empty after baking | The keys are in the Bake layer's action, played through the NLA | Look in the NLA editor. The active action is empty by design |
| It bakes only part of my animation | The bake uses Start / End, not the preview range or the action length | Set Start / End to the range you want |
| The wiggle is missing in Unreal / Unity | The exported file holds several takes, or Freeze was off | Follow **Exporting to a game engine** above |
| The first frames look stiff | The physics had no time to settle | Set Preroll to 10–30 |
| Bake to Disk Cache says "No frames were cached: … is frozen or muted" | Bake Result C froze the armature | Turn off Freeze (and Mute) on the armature, then bake the cache |
| Bake to Disk Cache says "No frames were cached. Check that this folder is writable" | The cache folder cannot be written | Pick another **Directory**, or save the `.blend` first |
| The buttons do not react | A bake is already running | Wait for the progress bar, or press Esc |
| "Wiggle bake cancelled" | You pressed Esc | Nothing was changed; press Bake Result C again |
| "Wiggle bake failed: …" | An error stopped the simulation | Nothing half-made is left behind. Fix the cause named in the message, or report the full message with your Blender version |
| "No bones to bake." | The armature has no bones | Select the correct armature |

Checked on Blender 5.0.1 and 5.2.5: with the checklist done, the baked result plays back identical to the live simulation.

---

**💡 Final Optimization Tip (The "Zero Waste" Rule)**
Use a **256px** guide image in **GroomForge PRO** for optimized UV layouts to ensure **Wiggle 2 RTX** physics run faster and more stable.
