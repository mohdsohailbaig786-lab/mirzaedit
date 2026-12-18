# MirzaEdit v0.1 (3D anime)

**MirzaEdit ek coding language hai — GUI-only 3D editor nahi.** Mohd Sohail Baig ke liye 3D characters, scenes, objects, VFX aur editing par focused browser language. General-purpose JavaScript execution scope mein nahi.

[Live playground](https://mohdsohailbaig786-lab.github.io/mirzaedit/) · [Language + editing docs](https://mohdsohailbaig786-lab.github.io/mirzaedit/#docs)

No build step. Plain JS tokenizer → recursive-descent parser → AST → tree-walking interpreter → Three.js scene. Three.js **0.160.0**, same-version OrbitControls/TransformControls, pinned jsDelivr imports. CDN/WebGL unavailable ho to friendly Hinglish help aati hai; editor/docs available rehte hain. Local development: root ko static HTTP server se serve karein; first load ke liye internet chahiye.

## Anime showcases — actual viewport PNG exports

### Sakura morning / daylight
![Anime daylight character, ring, bench and pink tree](mirzaedit-sakura-morning.png)

### Ember guardian / night + VFX
![Anime character with fire, sparks, smoke and glow](mirzaedit-ember-guardian.png)

Stylized anime direction: primitive humanoid, larger head, spiky hair, geometric eyes, distinct skin/hair/clothes and cel-ramp materials. Yeh photoreal asset pipeline nahi. Defaults: antialiasing, ACES, PCF soft shadows, key/fill/rim lights, gradient sky, matched fog, ground/grid. Inverted-hull outlines desktop only; phones par disabled. Heavy bloom/postprocessing nahi.

## Pehla program

~~~text
scene("Meri duniya", {sky:"#18243b", fog:[12,45]});
character("Ren", {height:3, color:"#7865bb", rim:true});
effect("aura", "fire", {attach:"Ren", position:[0,1,0], size:1.3, color:"#ff803f"});
animate("Ren", {duration:4, loop:true, steps:[{move:[1,0,0]},{move:[0,0,0]}]});
print("Salaam anime duniya!");
~~~

Ground/sky/fog ke saath anime humanoid, attached fire particles aur side-to-side motion banta hai. Orbit/pinch se dekhein; Pause keyframes aur particles dono rokta hai.

## Syntax: sirf 3D

Har statement command(arguments); hai. Semicolon optional, // comments allowed. Double-quoted strings, finite numbers, true/false, arrays aur options supported. Variables, arbitrary expressions, JS eval, general loops/functions nahi. Y up; coordinates world units; rotations degrees. Move/rotate/scale absolute hain, deltas nahi.

~~~text
scene("Subah", {background:"#bbdceb",sky:"#bbdceb",fog:[18,65],shadows:true,ambient:1.2,toneMapping:true,outline:true});
character("Aki", {height:3,color:"#46bfa9",position:[0,0,0],rim:true,partColors:{skin:"#ffd4be",hair:"#283354",eyes:"#426ac2",shirt:"#46bfa9",pants:"#273b58"}});
object("crate","box", {size:[2,2,2],color:"#ffaa66",position:[0,1,0],rotation:[0,30,0]});
move("crate",[2,1,0]);
rotate("crate",[0,90,0]);
scale("crate",[1.2,1.2,1.2]);
setColor("crate","#7788dd");
rename("crate","box1");
duplicate("box1","box2");
remove("box2");
light("sun","directional",{color:"#fff0d8",intensity:3,position:[4,8,3]});
camera({position:[6,4,8],lookAt:[0,1,0]});
animate("Aki",{duration:4,loop:true,steps:[{move:[2,0,0]},{move:[0,0,0],rotate:[0,180,0]}]});
pause();
play();
stopAnimation("Aki");
effect("aura","fire",{attach:"Aki",position:[0,1,0],size:1.2,color:"#ff803f",intensity:2,duration:0});
removeEffect("aura");
print("Salaam",3,[1,2,3]);
~~~

- scene(name, options?): new world resets old world. Optional background/sky hex, fog [near,far] or false, shadows/toneMapping/outline booleans, ambient 0–10.
- character(name, options?): head/torso/arms/legs plus anime details; height/color/position/partColors.
- object(name,type,options?): box size [width,height,depth], sphere [radius], cylinder/cone [radius,height], torus [radius,tube], plane [width,height]. A number fills dimensions. Defaults unit size; torus tube 0.25. Rotation [-90,0,0] makes plane horizontal.
- Shared material options: toon (default true), outline, rim, opacity 0–1, metalness/roughness 0–1. Metalness/roughness only affect toon:false physical materials. setColor on characters recolors clothing, not skin/hair.
- Unique names; rename preserves animation/effect references. Duplicate copies shape/character and current pose/color, not attached animations/effects. Remove also removes attached effects.
- Light types ambient/directional/point; color, intensity 0–20, position. Balanced defaults already exist.
- Camera position/lookAt; orbit/pan/zoom on by default.
- Animate duration is total seconds; steps are equally spaced absolute move/rotate targets. Optional loop false. One animation per target. stopAnimation removes it but keeps pose; GUI uses it on edited animated targets.
- Print writes literals to output. Full command examples/ranges are in playground Docs.

## VFX

Types **fire, sparks, smoke, glow**: lightweight Three.js Points, flicker/drift/rise/halo. Attach names an existing object/character and position becomes local offset; omit attach for world position. Size default 1; intensity 0–5 (default 1); duration seconds, **0 = indefinite**. Parent transforms carry effects. Pause/scrub share playback time. 96 particles/effect, max 24 effects. No postprocessing.

## Editing helpers generate code

Tap/click to select: gold bounds + gizmo. Move: drag selected surface for ground X/Z motion (height unchanged), or use gizmo axes/planes. Rotate/Scale: colored handles. Inspector changes name/color/position/rotation/scale live.

**Code source of truth:** GUI edits automatically append valid MirzaEdit commands in a marked **// auto-edit** block. Original statements are not rewritten. Run reconstructs edited scene. Manual code drafts must be Run before GUI editing. Undo/redo retains 50 snapshots, including Run/Clear and inspector/drag; restore restarts playback. Duplicate/delete and internal scene copy/paste supported (no attached animation/effects).

Timeline lists keyframes and allows play/pause/scrub; **keyframe editing is code-only in v0.1**. JSON exports metadata/code/generated edits/effects/animations, but JSON import is not implemented. PNG exports just viewport. Persistent download links and PNG preview are provided when automatic downloads are blocked.

Touch orbit/pinch in viewport; Scroll mode temporarily disables orbit/gizmos and enables page scrolling through viewport. Responsive 390px layout, 44px minimum buttons. localStorage autosave; storage failure does not stop session.

## Verification notes — December 18, 2026

Run self-tests executes 11 feature programs + 3 error programs, 26 assertions: all language features, VFX attachment/motion/removal, materials/quality, history, export payloads, generated-code reruns. It samples VFX-heavy anime scene and restores working program.

All 26 assertions passed at desktop 1536px and emulated 390px. Touch PointerEvent selection/ground dragging, actual inspector color/position handlers, duplicate/delete/copy-paste, undo/redo and code rerun were exercised at both widths. Trusted mouse gizmo drag checked too. No horizontal overflow at 390px; buttons measured at least 44px. These are automated browser/touch-input tests, **not physical-phone certification**.

Short earlier VFX samples: 30.7 fps desktop (638×430 renderer), 40.6 fps at 390px (325×330). Shared-host readings later varied below 30fps; sustained device performance is not guaranteed. Pixel ratio capped at 1.5; phone outlines disabled. Static shadows cached, animated shadows update at max 20Hz. Run the lab on target device and adjust scene quality options when needed.

## Boundaries / v0.2

Append-only sync, not in-place AST rewriting. No editable timeline UI, GLTF import, physics, rigging/skinning or reusable 3D functions yet. Humanoids are stylized primitives; VFX visual, not physical simulation. Names unique/nonempty ≤64 chars; limits 160 objects, 600 commands, 1–64 animation steps and duration 0.05–600s. Friendly line/token errors in Hinglish.

Next: AST-aware rewriting, editable keyframes, GLTF assets, richer anime rigs/materials, physics and 3D-only functions. Static GitHub Pages main/root; no server, accounts or analytics.
