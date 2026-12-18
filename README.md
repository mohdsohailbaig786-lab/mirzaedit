# MirzaEdit v0.2 (3D anime)

Browser mein anime 3D scenes banayein — plain-JS tokenizer, parser aur tree-walking interpreter; Three.js 0.160.0 pinned.

Live: https://mohdsohailbaig786-lab.github.io/mirzaedit/

## v0.2 mein kya naya hai
- AST source-span sync: original creator position/rotation/color aur existing transform/animate commands in-place update; rename references/attachments update. Naye commands aur function-generated edits append. Duplicate dependents hon to deletion remove command append karta hai.
- Timeline: selected object par Add key at scrub; time, move/rotate XYZ, linear/ease-in/ease-out aur delete. Explicit step time optional; purana equally-spaced animate supported.
- model(name,url,options): self-contained GLTF/GLB URL/file upload; transform, tint, rename/remove/duplicate aur root animation. models/crystal.gltf self-made CC0 sample hai (2 KB se kam); embedded sample bhi playground mein.
- physics(name,{gravity:9.8,bounce:0.8,friction:0.2}): ground aur equal-mass sphere pair approximation. enabled:false off karta hai. Max 40 bodies; animated bodies kinematic.
- define/call: parameterized command-array functions, sirf whitelisted 3D commands, no JS eval ya general-purpose loops.
- Hair spiky/short/long, hairColor/eyeColor/outfitColor, rimIntensity; idle/wave/fight poses (discrete, not skeletal rigs).
- Source-based JSON import/export; internal clipboard animation/effects attachments rebind karta hai.

## Chhota example
```text
scene("Crystal dojo");
character("Aki",{hairStyle:"long",hairColor:"#4455ee",pose:"wave"});
model("gem","./models/crystal.gltf",{position:[2,1,0]});
animate("gem",{duration:4,loop:true,steps:[{time:2,rotate:[0,180,0],easing:"ease-in"},{time:4,rotate:[0,360,0],easing:"ease-out"}]});
object("ball","sphere",{size:[0.5],position:[-2,4,0]});
physics("ball",{bounce:0.8});
```

## Verification lab
Playground mein Run self-tests: v0.1 ke 11 feature programs + 3 errors, total 26 assertions. Purani append-only assertion ko v0.2 AST-sync assertion se replace kiya hai; baqi feature coverage retained. Run v0.2 tests: 21 feature assertions + measured gravity/bounce behavior. Browser editing tests aur FPS results release report mein. PNG regression asli live renderer par test karein.

## Limits / performance
Model initial file max 2 MB; external resources ka total cap enforce nahi hota. Trusted self-contained GLB/embedded-buffer GLTF use karein, URL par CORS allowed ho. Draco/KTX decoders aur skeletal clip playback nahi. Tint textures/custom shader materials ko fully recolor nahi karta. Upload data URL editor/JSON mein embed hota hai: autosave storage quota apply, JSON import max 4 MB. Mobile recommendation <20k triangles, <1k textures; Fast quality shadows off aur pixel ratio 1.

Physics approximate spheres hain, mesh solver nahi; dt capped, fast objects tunnel kar sakte hain. Friction ground tangential velocity par; scrub sirf animation ko rewind karta hai, physics ko nahi. JSON source round-trip hai, instant simulation-state checkpoint nahi.

Roman Urdu/Hinglish command reference, in-place vs append details aur examples live playground ke docs mein. v0.1 commands, editing history (50), VFX, orbit, local autosave, JSON/PNG export preserved.

## v0.3 candidates
Better physics, skeletal animation rigs, asset library.
