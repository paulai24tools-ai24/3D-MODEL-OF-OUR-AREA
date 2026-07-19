# Hosapalya 3D — Master Prompt & Project Brief

This document is the single source of truth for the **Hosapalya 3D Living Neighbourhood**
project. Paste the "MASTER PROMPT" section into a new Claude conversation any time you
want to continue, regenerate, or hand this project to someone else — it contains
everything needed to pick up exactly where this one left off.

---

## 1. What this project is

A **walkable, toy-world 3D model** of Hosapalya (Mangammanapalya area, Bengaluru),
built for sightseeing and community visualization — not a technical CAD map, but an
**immersive, dimensional experience**: the feeling of stepping into a Doraemon/Shin-chan
style anime world, where a flat map becomes a place you can actually walk through.

**Primary use case:** urban-planning / community visualization + personal portfolio piece
(AI generalist brand — showing high-craft, end-to-end builds).

**It is one single, self-contained HTML file** — `Hosapalya_3D_Model.html` — built with
Three.js (r128). No install, no build step. Opens directly in any browser, desktop or
mobile.

---

## 2. Core experience (what's already built)

- **Two camera modes**, switchable anytime:
  - 🛰 **Macro / orbit** — see the whole ward from above. Mouse-drag / one-finger to
    orbit, scroll / pinch to zoom, right-drag / two-finger to pan.
  - 🚶 **Walk** — first-person, eye-level street view. Desktop: WASD + mouse-look,
    Shift to run. Mobile: on-screen joystick (left) + drag-to-look (right side of
    screen). Buildings block movement like a real game (collision).
- 🌙 **Day/Night toggle** — windows light up, shop signs glow, street lamps switch on,
  sky and fog blend smoothly.
- 🏷 **Toggleable landmark labels** (Park, Playground, Rangamandira, Bus Stop, Market
  Street, Metro Corridor, 2nd Cross…).
- 🗺 **Live minimap** with a directional player marker, always visible.

---

## 3. What's placed in the world (data-driven from real reference photos)

Reference photos supplied: aerial tower-block shots, ground-level Bengaluru residential
streets (narrow lanes, 3–5 floor buildings, parked scooters), a busy palm-tree junction,
and Snapchat 3D-map screenshots of Mangammanapalya / Hosapalya showing real POIs
(Rangamandira, Cake Factory, "2nd Cross").

Built into the scene:
- **Homes**: 2–5 floor buildings with two-tone painted facades (peach/green/coral
  panels), balcony rails, black rooftop water tanks — matching the real street photos.
- **Towers**: 9–15 floor apartment blocks along the arterial/metro corridor.
- **Named shops** with glowing signboards, pulled directly from the uploaded photos:
  Gokul Medical & Omini Clinic (glowing green medical cross), Dodla Dairy (Milk & Milk),
  Nandini Milk, Cake Factory, SPS Tent House, Smile Salon & Academy, Iyengar Bakery.
- **Street furniture**: power poles with sagging wire bundles, a transformer pole,
  street lamps, bus stops, stone compound walls, street-food/milk carts.
- **Street life**: parked cars, autos, leaning scooters, coconut palms, regular trees,
  ~46 animated walking people (toy-anime style: round heads, simple torsos, swinging
  legs).
- **Landmarks**: a park (lawn, pond, winding path, benches), a playground (slide,
  swings, roundabout), the Rangamandira community hall (tiled roof, columns, lawn).

Everything is generated from a small **CITY config object** at the top of the script
(road positions, zone locations, world size) — so real map data can be dropped in
without touching the rendering code.

---

## 4. Bugs found & fixed this session (for the changelog / commit message)

1. **Runtime crash on load**: `Object.assign(mesh, {position: new THREE.Vector3(...)})`
   was used in three places (tower parapets, home parapets, shop bodies) to try to set
   a mesh's position. Three.js does not allow overwriting `position` this way — it
   threw `TypeError: Cannot assign to read only property 'position'`, which stopped the
   whole scene from building.
   **Fix**: replaced all three with the correct `mesh.position.set(x, y, z)` pattern.
2. **Verification method**: rather than only re-reading the code, the fix was confirmed
   by actually executing the full scene-construction logic in a headless Node
   environment against the **real Three.js r128 library** (with a mocked DOM/canvas),
   catching the exact error Three.js throws — then re-running after the fix to confirm
   a clean build with zero errors.

---

## 5. Open questions for the next round (human-in-the-loop)

Please answer these before the next iteration, so the model can move from
"illustrative toy layout" to "matches the real place":

1. **Real map data** — share the map link / GPS boundary for Hosapalya so the road
   network, block shapes, and shop locations can be replaced with the real layout
   (currently a generated grid).
2. **Missing landmarks** — any temple, school, gym, specific named apartment complex,
   or other landmark that must appear?
3. **Aesthetic direction** — keep pushing further toward bright/rounded toy-anime style,
   or dial it back toward photorealism?
4. **Contacts / GitHub upload** — confirm exactly what you want pushed to the repo (just
   this HTML file + this brief, or additional photos/assets too), and whether the repo
   is public or private. Claude cannot upload files to GitHub directly in this session —
   see Section 7 for how to do it yourself in a couple of minutes.

---

## 6. MASTER PROMPT — paste this into a new conversation to continue

```
I'm building "Hosapalya 3D" — a walkable, toy-world 3D model of the Hosapalya /
Mangammanapalya neighbourhood in Bengaluru, for community visualization and as a
portfolio piece. It's a single self-contained HTML file using Three.js (r128), with
two camera modes (macro orbit + first-person walk with collision), day/night toggle,
toggleable landmark labels, and a live minimap.

The scene is data-driven from a CITY config (road grid, zone positions) and is
populated with: colourful 3-5 floor homes with rooftop water tanks, 9-15 floor towers
along an arterial/metro corridor, named shops with glowing signboards (Gokul Medical,
Omini Clinic with a green cross, Dodla Dairy, Nandini Milk, Cake Factory, SPS Tent
House, Smile Salon), power poles with sagging wires, street lamps, bus stops, stone
compound walls, parked cars/autos/scooters, coconut palms and trees, ~46 animated
walking people, a park, a playground, and the Rangamandira community hall.

I have the current working file [attach Hosapalya_3D_Model.html]. Please:
1. Read it fully first.
2. [Insert your specific next request here — e.g. "replace the road grid with this
   real map data: ...", "add a temple near X", "make it more photorealistic", etc.]
3. Before shipping, actually execute the scene-building JS headlessly against the real
   Three.js library (not just a syntax check) to catch any runtime errors, the way we
   did last time — the earlier bug (Object.assign overwriting mesh.position) only
   surfaced that way.

Follow the three-step process: (1) clear thinking about what changes, (2) use the
context/photos/map I provide, (3) confirm with me before finalizing anything with
side effects (like actual GitHub pushes).
```

---

## 7. Uploading to GitHub — what Claude can and can't do

Claude in this chat interface **cannot log into GitHub, authenticate, or push commits
on your behalf** — that would require entering credentials or tokens, which is outside
what Claude does here. What Claude *can* do is prepare the files so upload takes you two
minutes:

**Quick manual upload (no git needed):**
1. Go to your GitHub repo → **Add file → Upload files**.
2. Drag in `Hosapalya_3D_Model.html` and this `Hosapalya_3D_Master_Prompt.md`.
3. Commit directly to `main` (or a branch), e.g. commit message:
   `Add Hosapalya 3D neighbourhood model + project brief`.

**If you use git locally instead:**
```bash
git add Hosapalya_3D_Model.html Hosapalya_3D_Master_Prompt.md
git commit -m "Add Hosapalya 3D neighbourhood model + project brief"
git push
```

**About "uploading all my contacts to GitHub"** — worth flagging: GitHub repos
(especially public ones) are not a safe place to store personal contact lists, phone
numbers, or emails — that data would become permanently visible in the commit history
even if later deleted. If what you meant is uploading the *project files* (this HTML
model + brief), the steps above cover that. If you do mean actual personal contacts,
it's worth double-checking that's really where you want them to live.

---

## 8. File index

| File | Purpose |
|---|---|
| `Hosapalya_3D_Model.html` | The working 3D model — open directly in a browser |
| `Hosapalya_3D_Master_Prompt.md` | This document — full context, changelog, next steps |
