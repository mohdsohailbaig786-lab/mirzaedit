# MirzaEdit v0.3 (3D anime)

Browser mein anime 3D scenes banayein — plain-JS tokenizer/parser/tree-walking interpreter; Three.js 0.160.0 pinned.

Live: https://mohdsohailbaig786-lab.github.io/mirzaedit/

## Original anime character

Default character() ab original procedural anime-inspired model hai: shaped jaw, original textured anime eyes/highlights/lashes, mouth/nose/ears, layered ribbon hair, elongated proportions, outfit, articulated upper/lower limbs. No third-party anime mesh is shipped. Yeh entirely self-made stylized anime character hai, external model file nahi. Production anime quality ka claim nahi. Original sample assets CC0; Three.js MIT.

```text
scene("Sakura dojo",{background:"#bce0ef",shadows:false});
character("Aki",{model:"anime",height:3.2,hairStyle:"long",hairColor:"#253b58",eyeColor:"#36b9d2",outfitColor:"#409f92"});
animate("Aki",{preset:"walk",duration:1.4,loop:true});
character("Retro",{model:"primitive",position:[-2,0,0],pose:"wave"});
```

model:"primitive" retains the legacy look. style:"realistic-anime" is an alias for the same procedural anime model, not a photorealism claim. Walk/run are generated in-place joint clips; jump includes vertical root motion. No IK/foot locking, facial expressions, lip-sync, weighted deformation, cloth/hair simulation or clip blending. Foot sliding can occur. Import a properly licensed self-contained GLB using model() for other avatars; raw VRM and automatic imported-rig retargeting are not included.

## Skeletal keyframes and timeline

Joints (degrees XYZ): torso, head, leftUpperArm, leftLowerArm, rightUpperArm, rightLowerArm, leftUpperLeg, leftLowerLeg, rightUpperLeg, rightLowerLeg.

```text
character("Hero");
animate("Hero",{duration:2,loop:true,steps:[{time:1,joints:{leftLowerArm:[75,0,0]}},{time:2,joints:{leftLowerArm:[0,0,0]}}]});
```

Presets walk/run/jump work with code and timeline buttons. Timeline supports key add/time/move/rotate/easing/delete and per-key joint JSON. Original idle/wave/fight and root animate programs remain supported.

## Physics v0.3

```text
object("ball","sphere",{size:[.25],position:[-3,2,0]});
object("wall","box",{size:[.02,6,6],position:[0,3,0]});
physics("ball",{radius:.25,mass:3,velocity:[20,0,0],bounce:.7});
physics("wall",{static:true});
```

Up to160 bodies, adaptive1–8 substeps, mass-weighted sphere impulses; ground clamp and swept sphere versus expanded static world-AABB walls. Characters use a centered sphere approximation. Rotated walls are conservative AABBs; moving sphere-pair CCD and capsule/mesh collision are not implemented. Animated bodies are kinematic. Gravity/bounce/friction/radius/enabled still supported. Physics checkpoint buttons save/restore scene, body settings, transforms and velocities as JSON; restored checkpoint pauses. Ordinary scene JSON remains source-based.

## Assets and performance

Library lists original CC0 anime/primitive generators and four small bundled glTF gem variants: Crystal, Ruby, Emerald, Sunstone. Sky/material/preset insert buttons insert code. Custom valid GLB up to2MB can be added to browser localStorage; quota errors are friendly, Clear custom library frees its storage. No Draco/KTX decoders. URL loads require CORS. Existing model URL/file import, transform/tint/rename/remove/duplicate retained; imported skeletal clip playback not included.

Particles capped at24 effects ×96 particles; reset/remove disposes scene resources; hidden-tab rendering pauses; model cache capped to12 with eviction; geometry/texture counters shown. Performance numbers belong to the measured release report, not guaranteed device specifications.

## Verification

Playground self-tests:26 original assertions +23 v0.2 assertions +26 v0.3 assertions. Anime tests add15 assertions via verification helper. Two original direct-child-count checks now count descendant meshes because the bone hierarchy reparents meshes; feature coverage retained. `?verify=all` runs the suites and records viewport/touch/overflow/control checks. `window.sl.profileVFX()` performs an opt-in600-second foreground profile sampling every5seconds into localStorage mirzaedit-v03-profile. Background/hidden samples are marked invalid for continuous foreground claims.

Examples dropdown: Anime daylight walk, Anime aura guardian, skeletal walk/run,100-ball physics, four-asset garden, plus all v0.1/v0.2 examples.

## Preserved language/editor

scene/character/object(six shapes)/model; move/rotate/scale/setColor/rename/remove/duplicate; lights/camera orbit; animate duration/steps/loop/time/easing; fire/sparks/smoke/glow attach/remove; define/call parameterized 3D-only functions; print; AST-aware source-span editing with append fallback; timeline; JSON import/export; attachment clipboard; PNG export; undo/redo50; localStorage autosave; Hinglish line errors; mobile44px controls. No eval/general-purpose JavaScript. Model file2MB, scene JSON4MB, model recoloring limited.

## Future

More polished procedural anatomy, weighted deformation, facial expressions/blending, IK/foot planting, terrain and networking remain future work.
