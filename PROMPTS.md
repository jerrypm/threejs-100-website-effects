# 100 Three.js website effects: prompts

Each prompt produced the matching HTML file in this folder. Paste one into Claude or another coding assistant to get your own version of the effect.

---

# Hero Backgrounds

## 001 · Aurora Gradient Hero

Use it for: SaaS landing page hero, behind the headline and call-to-action  
File: `001-aurora-gradient-hero.html` · 1 quad, 1 draw call

Create an animated "aurora gradient" background for the hero section of a SaaS landing page in Three.js. Render one full-size quad with a ShaderMaterial: domain-warp 2D simplex noise to blend three brand colors over a near-black base so soft bands of color slowly flow, let the pointer gently bend the flow, add a fine film grain, and darken the left and bottom so the white headline and buttons stay readable. Keep the headline, copy and buttons as real HTML on top of the canvas. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 002 · Particle Constellation

Use it for: Developer-tools landing page hero, behind a centered headline, install command and buttons  
File: `002-particle-constellation-hero.html` · Up to 240 points and 3,000 link segments, 2 draw calls

Build a particle constellation background for the hero of a developer-tools landing page in Three.js. Use an OrthographicCamera in CSS pixels; about one point per 6,500 px² (max 240) drifts slowly and wraps at the edges, drawn as soft twinkling THREE.Points with a ShaderMaterial. Each frame, join points closer than ~150 px with a preallocated LineSegments buffer whose alpha fades with distance. Points within 200 px of the pointer (mouse or touch) gather into a loose halo around it and link to the cursor. A CSS radial gradient keeps the centered HTML headline, install command and buttons readable. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 003 · Wireframe Terrain

Use it for: AI / robotics startup hero, terrain flying toward the viewer below a left-aligned headline  
File: `003-wireframe-terrain-hero.html` · 11,476 vertices drawn twice + 1 sky quad, 3 draw calls

Create a low-poly wireframe landscape for an AI and robotics startup hero in Three.js. Displace one PlaneGeometry grid in a ShaderMaterial vertex shader with fractal simplex noise (flat valley, ridges on both sides) and scroll it toward the camera by snapping the mesh one cell at a time while offsetting the noise lookup. Draw it twice: dark flat-shaded facets (dFdx/dFdy normals, polygonOffset) that hide back lines, then an orange wireframe that fades into the horizon with a LiDAR-style scan pulse. A sky quad adds a warm horizon glow; the cursor steers the camera. HTML text and a telemetry card sit on top. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 004 · Liquid Chrome Blob

Use it for: Creative agency hero, a glossy liquid-metal object beside a left-aligned headline on a light page  
File: `004-chrome-blob-hero.html` · 36,481 vertices (sphere 240×150) + 1 shadow quad, 2 draw calls

Build a liquid chrome blob for a creative agency hero in Three.js, on a warm off-white page with the headline left and the blob right (above the text on phones). Use a dense SphereGeometry with a mirror-like MeshPhysicalMaterial (metalness 1, a little iridescence) lit by a RoomEnvironment PMREM with added orange, blue and black panels. In onBeforeCompile, displace vertices with slowly morphing 3D simplex noise and recompute normals from two neighbour points. The blob turns and bulges toward the cursor, a click or tap sends a wobble pulse, and a canvas-texture contact shadow sits beneath it. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 005 · Floating Shapes

Use it for: Friendly consumer app hero on a light background, pastel shapes floating around a centered headline  
File: `005-floating-shapes-hero.html` · 22 meshes from 7 shared geometries, about 8k vertices, 2 render passes (shadow + color)

Create a playful floating-shapes background for a habit-tracking app hero on a light cream page with a centered headline and app-store buttons. In Three.js, scatter about 22 pastel primitives (RoundedBoxGeometry, spheres, tori, capsules, cones, icosahedra) in three depth layers around the text, keeping the middle clear. Light them with a HemisphereLight and a warm DirectionalLight casting soft PCFShadowMap shadows onto an invisible ShadowMaterial plane. Each shape bobs and spins on its own timing; cursor parallax moves near shapes more than far ones, shapes lean away from the pointer, and tapping one makes it pop with a spring (Raycaster). Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 006 · Fluted Glass

Use it for: Interior / architecture studio hero, a reeded glass panel over a sunlit 3D still life, headline on the glass  
File: `006-fluted-glass-hero.html` · 7 meshes (about 7k vertices) + 1 full-screen pass, 3 render passes per frame (shadow, scene, glass)

Create a fluted (reeded) glass hero for an architecture studio in Three.js. Build a sunlit still life (terracotta ExtrudeGeometry arch, rolling ochre sphere, sage column, floating cobalt disc) on a plaster wall, lit by a HemisphereLight and a distant SpotLight projecting a canvas-drawn window-and-leaves gobo with shadows. Render it to a multisampled WebGLRenderTarget with mipmaps; a full-screen ShaderMaterial then turns the left 60% (bottom on phones) into reeded glass: each flute is a small cylindrical lens offsetting UVs, with chromatic dispersion, textureLod frost, groove shading and a bright edge bevel. The rest stays clear; the cursor slides and bends the flutes. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 007 · Event Horizon

Use it for: Deep-tech / space mission launch hero, a cinematic black hole behind a bottom-left headline  
File: `007-black-hole-hero.html` · 1 quad, 1 draw call, up to 110 ray steps per pixel (about 45 typical)

Create a cinematic black hole background for a deep-tech space mission launch hero in Three.js. One full-screen ShaderMaterial quad raymarches light around a black hole: rays start on a bounding sphere, bend with a Newtonian approximation (acceleration −1.5·h²·r/|r|⁵), are captured inside the horizon, and otherwise sample a procedural starfield in their bent direction, forming an Einstein ring. Where rays cross the equatorial plane, shade a thin accretion disk with streaky orbiting noise, a warm temperature gradient, Doppler beaming that brightens the approaching side, and gravitational redshift. Add haze, filmic tone mapping, grain and dynamic resolution; the cursor orbits the camera. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 008 · Silk Ribbons

Use it for: Fashion / beauty brand hero, satin ribbons flowing across the top of an editorial layout  
File: `008-silk-ribbons-hero.html` · 5 ribbons × 3,971 vertices (19,855 total), 5 color + 5 shadow draw calls + 1 shadow wall

Create a silk ribbon hero for a fashion and beauty label in Three.js, on a pale blush page with an editorial serif headline below. Five long PlaneGeometry strips use MeshPhysicalMaterial with sheen and light clearcoat in champagne, blush and ivory tones. In onBeforeCompile, bend each strip into a travelling wave with a slow twist and edge flutter, recomputing normals from neighbour points so highlights roll correctly; a matching MeshDepthMaterial casts soft shadows onto an invisible ShadowMaterial wall. Light with a RoomEnvironment PMREM and a warm key light. The cursor lifts the silk toward the viewer, and a click or tap sends a rippling gust. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 009 · Ink Wash Mountains

Use it for: Tea house / travel brand hero, an ink-wash landscape painted on rice paper behind the headline and booking bar  
File: `009-ink-wash-hero.html` · 1 quad, 1 draw call, 5 ridge layers + 5 mist banks per pixel

Create an East Asian ink-wash landscape for a tea-journey travel brand hero in Three.js. One full-screen ShaderMaterial quad paints on rice paper (a tileable CanvasTexture of grain and fibers): five mountain ridges from ridged 1D noise, each with a dark wet rim, ink thinning downward, stretched-noise brush texture and bled edges, far ridges pale blue-grey and near ones almost black, every base dissolving into drifting fbm mist. Add a vermilion sun and a canvas-drawn red seal stamp. The landscape pans slowly; the cursor adds per-layer parallax and parts the mist. Peaks stay low behind the left text column. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 010 · Doorway of Light

Use it for: Film / game studio trailer hero, a lit doorway at the end of a dark corridor behind the title and trailer buttons  
File: `010-light-doorway-hero.html` · 1 full-screen quad + 2,400 points, 2 draw calls, 36 + 12 volume samples per pixel

Create a cinematic doorway-of-light hero for a game studio trailer page in Three.js. A full-screen ShaderMaterial reconstructs camera rays and intersects them analytically with a concrete corridor. At its end a bright doorway with a silhouetted figure lets in low sun: points whose projection onto the door plane falls inside the door (and outside the figure) are lit, giving a floor light patch, a long shadow and raymarched volumetric shafts with Henyey-Greenstein scattering. Wet puddles reflect it with Fresnel; add a halo, filmic grade and grain, plus 2,400 THREE.Points dust motes glowing only in the beam. The cursor nudges the camera. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Section Backgrounds

## 011 · Wave Divider

Use it for: Animated transition band between a dark stats section and a light pricing section on a SaaS marketing page  
File: `011-wave-divider.html` · 4 wave meshes, 2,892 vertices, 4 draw calls

Build an animated 3D wave divider in Three.js that sits between two sections of a payroll SaaS page: a dark navy "by the numbers" section above and a cream pricing section below. Render four stacked wave curtains with a PerspectiveCamera; each is a PlaneGeometry whose top edge is displaced in a ShaderMaterial vertex shader by summed sine waves, with a little depth undulation, a bright lip lit from the wave slope and a soft transparent shadow strip that falls on the layer behind. Colors step from navy through blue and sea green to the exact cream of the next section, so the band blends into both sections. Moving the cursor along the divider raises a smooth swell under it; when idle the swell travels on its own. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 012 · Bokeh Lights

Use it for: Testimonials section of an event-venue software site, glowing behind glass quote cards  
File: `012-bokeh-testimonials.html` · up to 150 instanced discs (scaled to section area) + 1 backdrop quad, 2 draw calls

Create a soft "bokeh lights" background for the testimonials section of an event-venue software website in Three.js. Draw about 150 out-of-focus light discs as one InstancedBufferGeometry of billboard quads with a ShaderMaterial and additive blending: each disc gets a depth, a warm color (amber, rose, champagne, a little teal), a size and softness that grow the further it is from the focal plane, a faint brighter rim like a real lens, a slow wandering drift and a gentle twinkle. A full-screen gradient quad behind it gives a deep plum backdrop with a vignette. The camera eases toward the pointer so near lights shift more than far ones. Quote cards are real HTML with frosted glass on top. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 013 · Gradient Fog

Use it for: Light-theme features grid of a note-taking app, a slow pastel fog drifting behind the feature cards  
File: `013-gradient-fog-features.html` · 1 quad, 1 draw call, 5-octave fbm

Make a soft "gradient fog" background for a light-theme features grid section of a note-taking app with Three.js. Use one full-size quad with a ShaderMaterial: layered fractal value noise (fbm), warped by a second noise field and slowly advected sideways, forms banks of pastel fog in peach, lilac and mint over a warm off-white base. Keep it airy by lightening the middle where the headline sits, add a faint paper grain, and let the fog lean gently away from the pointer like breath on glass. The feature cards are real HTML with white, slightly translucent surfaces and thin borders laid out in a responsive grid, so the fog shows in the gutters and through the cards. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 014 · Floating Icons

Use it for: Integrations section of a workflow-automation SaaS, app-style tiles drifting in depth around the search box  
File: `014-floating-icons-integrations.html` · 30 tiles, 2 instanced draw calls, about 53k vertices

Create a floating-icons background for the "integrations" section of a workflow-automation SaaS page with Three.js. Build about 30 rounded app tiles: one InstancedMesh of RoundedBoxGeometry bodies with a MeshStandardMaterial and per-instance colors, plus a second InstancedMesh of front-face planes whose ShaderMaterial picks a cell from one CanvasTexture atlas of 16 invented glyphs (bolt, calendar, chat bubble, layers, leaf, cloud and so on) drawn on gradient squares, so there are no real logos. Spread the tiles through depth, keep the near ones out of the central text column, let them rise slowly with gentle tumbling and wrap off-screen, and fade distant tiles into the pale blue-gray background with fog. The camera eases toward the pointer for parallax, and clicking or tapping a tile makes it spin. Search box, category chips and buttons are real HTML over a soft veil. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 015 · Topographic Lines

Use it for: Outdoor gear brand "built for the trail" section, animated contour map behind a split layout of copy and product specs  
File: `015-topo-lines-section.html` · 1 quad, 1 draw call, 26 contour levels

Create an animated topographic contour-line background for a section of an outdoor gear brand site in Three.js. Use one full-size quad with a ShaderMaterial: build a height field from fbm value noise that slowly evolves, then draw thin anti-aliased isolines with fract() and fwidth(), every fifth line thicker like an index contour, on a deep forest-green paper tone with a little grain. Tint the lines by elevation from moss to warm sand, and let the cursor raise a soft hill so the contours bunch up around it. Darken the left side so the headline column stays readable. The split layout (headline, copy, buttons on the left; a spec card with stats on the right) is real HTML over the canvas. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 016 · Rain on Glass

Use it for: Newsletter signup section of a café and coffee blog, rain sliding down a warm, blurred window  
File: `016-rain-glass-section.html` · 1 quad + 1 wipe pass, 2 draw calls, 2 canvas textures

Create a "rain on glass" background for the newsletter signup section of a café and coffee blog in Three.js. First paint a cozy, out-of-focus café interior into a canvas (warm lamp glows, string lights, a dark window frame) and blur it with the canvas filter, then use it as a CanvasTexture. Draw it on one full-size quad with a ShaderMaterial: a grid-based drop function makes larger drops that slide down in jerks with small trailing droplets plus a layer of tiny static beads, and each drop bends the background like a lens by offsetting the UV with its normal, sampling a sharper version of the image inside the drop while the rest stays blurred and slightly darkened. Moving the pointer wipes a soft clear patch that fogs back over. The heading, copy and email form sit in a real HTML card. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 017 · Pool Caustics

Use it for: Booking section of a spa and swim club, light dancing on a pool floor behind the session picker  
File: `017-caustics-pool-section.html` · 1 quad, 1 draw call, 4 ripple slots

Create a "pool caustics" background for the booking section of a spa and swim club website in Three.js. Use one full-size quad with a ShaderMaterial that looks down onto a tiled pool floor: draw a soft square tile grid with grout lines in aqua and turquoise, then add animated caustics made by summing two layers of warped Voronoi distance (the bright web where cell edges meet), with a tiny chromatic offset so the light lines fringe slightly, plus a slow wobble that refracts the tile grid like it is seen through moving water. Light falls off toward the edges and a pale band keeps the copy readable. When the pointer moves or taps, expanding ripple rings distort the floor around that point. Session cards with times and a book button are real HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 018 · Living Cells

Use it for: "Our science" section of a biotech company, a living tissue of cells behind the research pillars  
File: `018-voronoi-cells-section.html` · 1 quad, 1 draw call, 3x3 neighbor search per pixel

Create a "living cells" background for the "our science" section of a biotech company website in Three.js. Use one full-size quad with a ShaderMaterial that computes animated Voronoi cells: each cell center orbits slowly, the shader keeps the nearest and second-nearest distances to draw soft rounded membranes with a glowing rim, a darker cytoplasm gradient toward the edge and a small nucleus with a faint inner ring, and each cell gets its own tint between deep teal and violet that breathes over time. Cells near the pointer swell and brighten as if they are reacting to a stimulus. A dark vignette and a darker band behind the headline keep the copy readable. The headline, three research pillars and a stats row are real HTML over the canvas. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 019 · Halftone Field

Use it for: Services section of a risograph print studio, a halftone dot field that swells around the cursor  
File: `019-halftone-section.html` · 1 quad, 1 draw call, 2 halftone screens

Create a "halftone field" background for the services section of a risograph print studio website in Three.js. Use one full-size quad with a ShaderMaterial on warm paper: compute a slowly flowing tone from layered sine and value noise, then render it as two misregistered halftone screens like riso ink, a fluorescent pink screen at 15 degrees and a blue screen at 75 degrees, where each grid cell draws an anti-aliased dot whose radius follows the tone and the inks multiply where they overlap. Around the pointer the dots swell into a soft bulge that follows the cursor with easing, and taps leave a ring that ripples outward. Add paper fiber noise and keep a calm zone behind the headline. Service cards with prices are real HTML in a grid on top. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 020 · Launch Confetti

Use it for: "We just launched" announcement section of a team scheduling app, confetti tumbling behind the launch copy  
File: `020-confetti-launch-section.html` · up to 440 pieces (300 ambient + 140 burst pool), 2 instanced draw calls, 5,720 vertices

Create a "launch confetti" background for a "we just launched" announcement section of a team scheduling app in Three.js. Use two InstancedMeshes with a double-sided MeshStandardMaterial and per-instance colors: small paper rectangles and curled ribbon strips (a PlaneGeometry bent along its length). Simulate each piece on the CPU with gravity, air drag, a sideways flutter and its own tumbling spin, so pieces flash as they turn under a HemisphereLight and DirectionalLight. Ambient pieces drift down through depth and recycle at the top; a separate hidden pool fires from two corner cannons the first time the section scrolls into view, and again from the pointer on every click or tap (the click point is unprojected onto the z = 0 plane). Pointer movement adds a gentle wind. The canvas is transparent over a coral CSS gradient; the badge, headline, buttons and three "what's new" cards are real HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Product Showcase

## 021 · Watch Turntable

Use it for: Smartwatch product page, the hero product block with band color swatches and add-to-bag  
File: `021-watch-turntable.html` · 14 meshes, about 13k triangles, 1 shadow-casting light

Build the hero block of a smartwatch product page in Three.js on dark graphite: the watch turns on a brushed-metal turntable beside the name, price, band swatches, size buttons and Add to bag. Model it from a RoundedBoxGeometry case, crown and button, a glass front with a CanvasTexture watch face and a looped band built as a custom strip geometry. Use RoomEnvironment through PMREMGenerator, a shadow-casting key light and a canvas contact shadow. Dragging the canvas spins the turntable with inertia (touch-action: pan-y); swatches recolor band, case and face rings; size buttons scale the watch and update the price. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 022 · Phone Mockup

Use it for: Mobile app landing page, the hero block that shows the real app screens beside the download CTA  
File: `022-phone-mockup-tilt.html` · 12 meshes, about 7.6k triangles, up to 6 lazily drawn 600×1280 screen textures

Create a personal-finance app landing hero in Three.js on warm cream: copy on the left, a 3D phone on the right that tilts toward the cursor, sways when idle and has two floating notification cards. Build the phone from RoundedBoxGeometry with a metal MeshPhysicalMaterial frame, buttons and camera bump, lit by RoomEnvironment through PMREMGenerator. The screen is a ShaderMaterial with an SDF rounded mask, camera pill and moving glare that slides or cross-fades between CanvasTexture app screens drawn with the 2D canvas API. HTML tabs switch the screen and a toggle switches light and dark themes. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 023 · Bottle Configurator

Use it for: Skincare shop product page, the configurable product image next to price, options and add-to-cart  
File: `023-bottle-configurator.html` · 10 meshes, about 6.7k triangles, 1 transmission pass

Build a skincare product block in Three.js: copy, a 3D serum bottle on a plinth, then options, price and add-to-cart. Model the pump bottle with LatheGeometry profiles for glass, liquid, collar and pump, and wrap a CanvasTexture label on an open cylinder segment. Use MeshPhysicalMaterial transmission, thickness and attenuation color for the glass, lit by RoomEnvironment through PMREMGenerator, with a canvas contact shadow. Buttons switch tint, finish (frosted, gloss, soft-touch) and size, which also changes the price; colors ease over. The bottle sways and can be dragged to turn (touch-action: pan-y). Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 024 · Exploded View

Use it for: Headphones product page, the "what's inside" spec section with an exploded view and numbered callouts  
File: `024-headphones-exploded.html` · 28 meshes, about 28k triangles, 5 projected callouts

Build the "what's inside" spec section of a headphones page in Three.js on deep navy with lime accents, next to a numbered spec list. Model the headphones from LatheGeometry cups and driver cones, TorusGeometry cushions and yokes, CanvasTexture circuit board, battery and cover plate, and a TubeGeometry headband, lit by RoomEnvironment through PMREMGenerator over a blueprint grid. A range slider and an Explode / Assemble button drive a staggered, eased explode along the cup axis. Numbered HTML callouts with SVG leader lines follow projected anchors and stay inside the stage. Colorway buttons recolor it; dragging rotates it (touch-action: pan-y). Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 025 · Hotspot Tour

Use it for: Furniture product page, the main product view with clickable detail hotspots next to price and options  
File: `025-chair-hotspots.html` · 19 meshes, about 9k triangles, 4 hotspots, 1 shadow-casting light

Build a furniture product view in Three.js: a warm stone stage with a procedural oak lounge chair beside a product card with price, swatches and add-to-basket. Model the chair from tapered CylinderGeometry legs and RoundedBoxGeometry rails, armrests and bouclé cushions with canvas wood grain and a bouclé bump map, RoomEnvironment lighting and PCF shadows on a ShadowMaterial floor. Four numbered hotspots are HTML buttons placed from projected 3D anchors that dim when facing away; clicking one turns the chair to its best angle and opens a tooltip (a bottom sheet on phones). Dragging turns the chair (touch-action: pan-y). Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 026 · Engraving Render

Use it for: Heritage brand product page, the product plate beside the story, finish options and basket button  
File: `026-etched-product.html` · 13 parts drawn up to four ways (54 draw calls), about 26k triangles, 4 projected patent labels

Build a heritage-brand product page in Three.js: a brass box coffee mill (RoundedBoxGeometry, LatheGeometry, ExtrudeGeometry crank) drawn like a patent engraving on cream paper, slowly rotating. Draw each part twice: a ShaderMaterial that turns view-space lighting into wobbly hatch lines along the UVs, thicker and cross-hatched in shadow, antialiased with fwidth, plus inverted-hull outlines and EdgesGeometry creases; and photoreal MeshPhysicalMaterials lit by RoomEnvironment. Engraving / Photoreal buttons sweep a vertical wipe between them and swap the paper for a green studio backdrop. Italic patent letters follow projected anchors; finish buttons change the brass and price; dragging turns it. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 027 · Fabric Swatches

Use it for: Furniture configurator, the room preview above fabric swatches, size options and the order button  
File: `027-sofa-swatches.html` · 51 meshes, about 19k triangles, 8 fabric swatches, 1 shadow-casting light

Build a sofa configurator in Three.js: a room preview (sage wall, oak floor, side table, PCF shadows) above price, fabric swatches, size buttons and an order button. Model the sofa from RoundedBoxGeometry parts with box-projected UVs so the weave keeps one scale. Generate five fabrics on a canvas (linen, bouclé, velvet, corduroy, herringbone) as color and bump maps and draw the same canvases into the swatch buttons. A swatch click sweeps the new fabric across the sofa with an onBeforeCompile map mix and sets sheen and roughness; size buttons resize the frame and drop the cushions in. Dragging orbits within limits (touch-action: pan-y). Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 028 · Coffee Steam

Use it for: Coffee roaster shop, the featured-coffee product block with bag options, price and basket button  
File: `028-coffee-steam.html` · 13 meshes, 26 bean instances, 3 steam planes, about 17k triangles

Build the featured-coffee block of a roaster's shop in Three.js: a dark full-bleed section with copy, coffee and size buttons and add-to-basket beside a 3D still life. Model a glazed LatheGeometry cup with a TubeGeometry handle on a saucer, a stand-up pouch from two bulged planes with a CanvasTexture label, instanced beans and a walnut board, lit by RoomEnvironment and a warm shadow-casting key light. Steam is three camera-facing planes with a ridged-fbm ShaderMaterial scrolled upward, bent in the vertex shader and blended additively; the pointer stirs it. Buttons redraw the label, tint the coffee and resize the bag. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 029 · Assembly Guide

Use it for: Furniture brand support page, an interactive step-by-step assembly guide next to the parts list  
File: `029-assembly-steps.html` · 13 parts, about 3.2k triangles, 7 steps, 1 shadow-casting light

Build an assembly guide for a furniture support page in Three.js: an HTML panel (progress, "Step N of 7", instructions, parts, Previous / Next) beside a work mat with an oak bookcase's flat-pack parts. Each step flies its parts into place along lifted Bezier arcs while their rotation slerps, with a dashed EdgesGeometry ghost where they land and a dashed trajectory; current parts pulse with an emissive accent and an inverted-hull outline, and projected letter tags match the parts list. The camera eases to a new angle per step; Previous plays it backwards. RoundedBoxGeometry, canvas textures, PCF shadows; drag to orbit. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 030 · Ring Sparkle

Use it for: Jewelry shop product page, the hero product view between the title and the metal, carat and size options  
File: `030-ring-sparkle.html` · 20 meshes, 1 center stone, 8 pavé instances, 22 sparkle points, about 16k triangles

Build a jewelry product hero in Three.js on deep plum: centered title, a slowly turning solitaire, and an options bar (metal, carat, stone, size, Add to bag) below. Model a comfort-fit LatheGeometry band, a six-prong TubeGeometry head and a round brilliant from a custom faceted BufferGeometry, plus InstancedMesh pavé. Use MeshPhysicalMaterial transmission with ior 2.42 and dispersion for the stones, an additive fire pass with per-channel refraction into a CubeCamera map, RoomEnvironment lighting and a backdrop that fades into the page color. A Points shader draws four-ray sparkles that flash as facets turn. Dragging spins the ring; buttons restyle it and update the price. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Text Effects

## 031 · Particle Headline

Use it for: Product launch hero, the product name rendered as a particle headline above the pitch and pre-order button  
File: `031-particle-text-assemble.html` · About 9,000 particles on desktop (about 5,000 on phones), 1 draw call

Build a product launch hero for a smart speaker whose name is a particle headline in Three.js. Draw the name on an offscreen canvas with a heavy system font (two lines on phones), sample its pixels on a jittered grid and make each filled sample a particle in one THREE.Points with a custom ShaderMaterial. On load the particles fly in from a scattered cloud and assemble, timed in the vertex shader. The cursor scatters nearby particles and the word heals behind it, a click sends a shockwave, and a ghost pointer drifts through when idle. Gold-to-coral on dark navy; a hidden h1, copy and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 032 · Kinetic Type Ribbon

Use it for: Creative agency hero, a full-bleed band of twisting type ribbons between the headline and the intro copy  
File: `032-kinetic-ribbon-text.html` · 2 ribbons × 1,204 vertices, 2 draw calls

Create a kinetic type band for a creative agency hero in Three.js. Two long ribbons cross a cream page; each is a segmented PlaneGeometry that a ShaderMaterial vertex shader bends into a travelling wave and twists around its length. Draw the services in a heavy system font with star separators on a canvas, use it as a repeating CanvasTexture sized to the ribbon height times the pixel ratio, and scroll it endlessly in opposite directions. Back faces un-mirror the text and swap the two colours. Pointer movement and scrolling fling the ribbons faster before they ease back. Headline, copy and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 033 · Liquid Title

Use it for: Designer portfolio hero, the name set as a large serif title that ripples like water under the cursor  
File: `033-liquid-distortion-title.html` · 1 quad, 1 draw call, 32 ripple sources

Make a liquid title for a designer's portfolio hero in Three.js. Paint the hero on a canvas sized to the container times the pixel ratio: forest green, a faint dot grid and a large italic system-serif name placed where an empty slot sits in the HTML (two lines on phones). Show it on a full-screen quad with a ShaderMaterial. The pointer drops ripples into a 32-slot ring buffer of vec4 uniforms; the shader sums damped rings, displaces the texture lookup along the wave gradient with slight RGB separation and adds crest glints. Clicks splash bigger, and a ghost pointer ripples the name when idle. A hidden h1, bio and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 034 · Rotating Type Ring

Use it for: Agency services section, the service names wrapped around a slowly rotating 3D cylinder next to the service descriptions  
File: `034-text-cylinder-marquee.html` · 6 bands × 130 vertices, 6 draw calls

Build an agency services section with the service names wrapped around a rotating 3D cylinder in Three.js. Draw each name on its own canvas in a bold system font, sized to the band height times the pixel ratio, and map it onto an open-ended CylinderGeometry band; stack six bands spinning at different speeds and directions. A ShaderMaterial makes front faces ink-dark and the inside pale, fading at the silhouette. Dragging adds spin with inertia, the ring leans toward the cursor, and clicking a service in the HTML list highlights its band and turns it to the front. List, copy and buttons stay HTML; on phones the ring sits above the list. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 035 · Glitch Title

Use it for: Esports tournament page, the event name as a glitching title above the match schedule  
File: `035-glitch-title.html` · 1 quad, 1 draw call

Create an esports tournament hero with a glitching title in Three.js. Paint the event name on a canvas sized to the container times the pixel ratio (heavy italic system font, placed where an empty HTML slot sits, two lines on phones) and show it on a full-screen quad with a ShaderMaterial. Using stepped time and hashed noise, shift random slices and blocks sideways, pixelate rows, split red and cyan channels and add scanlines, outputting premultiplied alpha over a dark CSS background. Glitch intensity idles low with random bursts and spikes on hovering the title or clicking. A hidden h1, details, buttons and match cards stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 036 · Letter Blocks

Use it for: Kids' learning app hero, the headline spelled out with chunky toy letter blocks that drop in, hop and flip  
File: `036-letter-blocks.html` · 11 blocks (shared geometry, 1,944 vertices each), 12 draw calls plus shadow pass

Build a phonics app hero for young children where "LEARN & PLAY" is spelled with chunky 3D toy blocks in Three.js. Each letter is a RoundedBoxGeometry block with UVs remapped into a 3×2 CanvasTexture atlas: capital on the front, lowercase on the back, dots, stars and stripes elsewhere, in crayon colours. A directional light casts shadows onto a ShadowMaterial floor. Blocks drop in with a bounce, random blocks hop and turn when idle, hover lifts a block, and clicking one (Raycaster) spins it while an HTML caption names the letter sound. Two rows on phones; a hidden h1, copy and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 037 · Burn Reveal

Use it for: Film premiere teaser page, the title burning into view through a noise dissolve with glowing embers at the edge  
File: `037-dissolve-reveal-text.html` · 1 quad + 600 ember particles, 2 draw calls

Create a film premiere teaser where the title burns into view in Three.js. Draw the title in a wide-tracked system serif on a canvas sized to the container times the pixel ratio (more lines on narrow screens) and show it on a full-screen quad with a ShaderMaterial. A reveal uniform sweeps a threshold through layered value noise: revealed pixels show the title, a thin band at the threshold glows white-hot to deep red, and soot darkens the letters just ahead. A THREE.Points system adds rising, flickering additive embers. It plays on load, a Replay button burns it away and back, and the pointer heats the edge. A hidden h1, copy and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 038 · Type Tunnel

Use it for: Design and technology conference hero, an endless tunnel lined with the conference themes behind the event details  
File: `038-marquee-tunnel-text.html` · 1 tunnel mesh (4,160 vertices), 1 draw call

Build a conference hero where the camera drifts forever through a tunnel lined with words, in Three.js. Draw the conference themes in a bold system font on a wide canvas strip with alternating accent colours and use it as a repeating CanvasTexture inside an open-ended CylinderGeometry rendered BackSide. A ShaderMaterial wraps the strip as one continuous helix so the text never breaks at a seam, scrolls it toward the camera and fades into teal fog. The far end bends with a slow sine, the camera leans toward the pointer, and scrolling speeds up the flight. Date, headline and ticket buttons stay HTML in a centre card over a radial vignette. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 039 · Pixel Type

Use it for: Developer conference hero, the event name built from instanced cubes that the cursor pushes away  
File: `039-pixel-text-repel.html` · About 660 cubes on desktop (about 370 on phones), 1 draw call

Make a developer conference hero whose headline is built from 3D cubes in Three.js. Render the event name into a small canvas in a bold monospace system font, read the pixels back and place one cube per filled pixel in a single InstancedMesh with per-instance colours, lit on a graph-paper page. Each cube is a damped spring: the pointer, projected onto the text plane with a Raycaster, pushes nearby cubes away and toward the camera with a tumble, a tap sends a shockwave ring, a slow wave ripples the grid, and a ghost pointer sweeps through when idle. Coarser two-line grid on phones; a hidden h1, copy and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 040 · Neon Sign

Use it for: Cocktail bar website hero, the bar's name as a flickering neon sign mounted on a brick wall beside the opening hours  
File: `040-neon-sign-text.html` · 2 planes, 2 draw calls + bloom (5 blur levels)

Create a cocktail bar hero where the bar's name glows as a neon sign on a dark brick wall, in Three.js. Paint the sign on a canvas sized to its slot times the pixel ratio, with the tube in red, a blurred core in green and a per-piece id in blue. A ShaderMaterial reads each piece's colour and flicker level from uniform arrays and outputs HDR colour; EffectComposer with UnrealBloomPass and OutputPass adds the glow. The brick wall shader is lit by a blurred light-spill canvas scaled by the live flicker levels. Pieces stutter at random, one letter is faulty, and a click power-cycles the sign. Copy and buttons stay HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Scroll Animations

## 041 · Scroll Flythrough

Use it for: Product story page, a sticky full-screen scene the camera flies through while chapter cards scroll past  
File: `041-scroll-camera-path.html` · 1 spline, ~1,450 instances, 22 draw calls

Build a scroll-driven product story for a new electric rail line in Three.js. A sticky full-screen canvas shows a soft, pastel low-poly world in peach morning fog: a CatmullRomCurve3 defines the line, rails are TubeGeometry swept along offset copies of the spline, sleepers, city towers, pine trees, mountains and clouds are InstancedMesh placed relative to the curve, and the track rises onto a bridge over a bay before ending under a station canopy. A small train of RoundedBoxGeometry cars rides the spline and the camera follows it; scroll progress is computed from the section's getBoundingClientRect, smoothed with a damped lerp and mapped piecewise so each chapter card lands on its scene. The cursor nudges the view, clouds drift and boats bob when idle. Chapter cards are real HTML scrolling over the canvas with a light wash behind them. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 042 · Scroll Shatter

Use it for: "Break the old way" product story, a sticky scene that shatters and rebuilds while the story scrolls  
File: `042-scroll-shatter.html` · ~80 shards, 3 shared materials, 700 dust points

Build a scroll-driven "break the old way" story section for a release-automation SaaS in Three.js. A sticky full-screen canvas shows a thick glass pane whose front is a canvas-drawn messy legacy spreadsheet. The pane is pre-fractured into about 80 radial shards: jittered rings and spokes around an impact point, clipped to the rectangle and turned into ExtrudeGeometry pieces with separate materials for the front, back and glowing lime edges. Scroll progress, read from the section's getBoundingClientRect and smoothed with a damped lerp, first opens hairline cracks with a flash of light, then blows the shards outward with quaternion slerps, then flips and reassembles them so the back faces form a clean new dashboard. RoomEnvironment reflections, drifting dust Points, and a pointer tilt finish it. Story text scrolls over the canvas on dark cards. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 043 · Scroll Morph

Use it for: Three-step feature story, a sticky 3D shape beside the copy that morphs into a new form for each step  
File: `043-scroll-morph-shape.html` · 1 mesh, 18,785 vertices × 4 morph targets, 2 draw calls

Create a three-step feature story section for a team knowledge app in Three.js, on a warm off-white page. The left column holds a hero block and three feature steps, each one screen tall; the right column is a sticky canvas with a single glossy shape. Build one parametric grid and fill four morph targets with the same (u, v) layout: a sphere, a superquadric rounded cube, a torus and a 2,3 torus knot, all written as a generalized tube so the vertices line up and the morphs stay clean. Drive morphTargetInfluences from scroll progress taken from the section's getBoundingClientRect, smoothed with a damped lerp, holding each form while its step is centered. Use MeshPhysicalMaterial with clearcoat and RoomEnvironment reflections, shift the color per step, and add a soft canvas-texture contact shadow. The shape spins slowly when idle and follows the cursor. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 044 · Blueprint to Building

Use it for: Architecture firm case study, a sticky scene where a tower draws itself as a blueprint, then is built and lit as the story scrolls  
File: `044-blueprint-build-scroll.html` · ~1,500 line segments, 480 instances, 15 draw calls

Create a scroll-driven case study for an architecture studio in Three.js. A sticky full-screen canvas shows a twisting 13-storey tower on a navy blueprint grid. Every edge of the model (floor plates, glazing boxes, mullions, core, roof, neighbouring blocks, a dimension line) goes into one LineSegments geometry with per-segment order and duration attributes, and a ShaderMaterial draws each line from end to end as scroll progresses, bottom to top. Next, a horizontal clipping plane rises with a glowing scan sheet, turning the model into concrete slabs, bronze fins (InstancedMesh) and RoomEnvironment-lit glass, and the lines below it fade to dark mullions. Finally the sky dome and plaza shader move to dusk and a procedural interior shader switches on warm window bays one by one. Progress comes from the section's getBoundingClientRect, smoothed with a damped lerp, and the camera orbits as you scroll. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 045 · Helix Timeline

Use it for: Company history / "our story" page, a sticky 3D helix of milestones the camera climbs while the history scrolls  
File: `045-scroll-helix-timeline.html` · 1 tube, 600 instanced beads, 8 plaques, 12 draw calls

Build a scroll-driven company history page for a family-run outdoor clothing maker in Three.js. A sticky canvas on a warm cream page shows a tall helix: a TubeGeometry ribbon swept along a parametric spiral, about 600 small instanced beads spaced along it, and eight milestone plaques, each a rounded card with a canvas-drawn year, title and small icon on a CanvasTexture, placed on the spiral and turned to face outward. Scroll progress, read from the section's getBoundingClientRect and smoothed with a damped lerp, moves the camera up the helix and turns the spiral so the current milestone swings to the front; the active plaque scales up and brightens while the others fade back, and a progress color creeps up the ribbon through a shader uniform. The HTML milestone list scrolls on the left. The helix sways gently when idle and follows the cursor. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 046 · Day to Night

Use it for: Hotel / resort "a day with us" story, a fixed full-screen scene whose sky and light move from sunrise to night as the story scrolls  
File: `046-scroll-day-night.html` · ~26k vertices, 1,200 stars, 18 draw calls

Build a scroll-driven "a day at the resort" story page for a small cliffside hotel in Three.js. A fixed full-screen scene shows a low-poly cove: a sea plane whose vertices ripple in a vertex shader with sun glitter, layered headland silhouettes, a white hotel of stacked RoundedBoxGeometry terraces with a pool, palms built from cones and bent planes, and a lighthouse. Page scroll progress, read from the main section's getBoundingClientRect and smoothed with a damped lerp, drives the time of day through keyframed palettes: the sun disc and moon cross the sky dome shader, sky, fog, hemisphere and directional lights change color, stars fade in through a Points shader, and the hotel windows, pool and lighthouse beam switch on at dusk. The waves roll and the beam sweeps when idle. Story chapters (sunrise, noon, golden hour, night) are HTML cards that scroll over the scene, with a clock chip that tracks the hour. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 047 · Card Stack

Use it for: Pricing / plans page, a sticky deck of 3D plan cards that fans out, lines up for comparison and restacks as the page scrolls  
File: `047-scroll-card-stack.html` · 4 cards, ~1,100 vertices, 5 poses, 13 draw calls

Build a scroll-driven pricing section for an uptime-monitoring SaaS in Three.js. A sticky full-screen canvas on a light cool-gray page holds four plan cards. Each card is an ExtrudeGeometry rounded rectangle whose front cap carries a canvas-drawn plan (name, price, feature list, button) on a CanvasTexture, with a patterned back and a colored edge. Five poses are defined per card: a messy deck, a hand-of-cards fan, a side-by-side comparison row (a 2×2 grid on phones), a "pick" where the most popular plan comes forward with the others fanned behind it, and a neat restack. Scroll progress from the section's getBoundingClientRect, smoothed with a damped lerp, blends between poses with staggered smoothstep timing, quaternion slerps and a small lift so the cards never cut through each other. A directional light casts PCF shadows onto a ShadowMaterial backdrop, the deck tilts toward the cursor and bobs when idle, and a real HTML pricing table follows. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 048 · Particles to Logo

Use it for: Brand reveal / new identity launch page, a sticky particle cloud that assembles into the new logo as the story scrolls  
File: `048-scroll-particle-logo.html` · 26,000 particles, 1 draw call

Create a scroll-driven brand reveal page for an audio hardware company's new identity in Three.js. A sticky full-screen canvas on a deep teal page holds 26,000 points: draw the invented logo (a notched ring, a centre dot, a small ear shape and a heavy wordmark) on a 2D canvas, sample its filled pixels for target positions, and give every particle a second home in a tilted, slowly turning spiral galaxy. A ShaderMaterial blends each particle from galaxy to logo with its own staggered delay as the scroll progress (read from the section's getBoundingClientRect and smoothed with a damped lerp) increases, flattens the depth and brightens the mark once it has settled, and pushes particles away from the cursor in the logo plane. Colors move from galaxy hues to a mint-to-amber gradient across the mark, with additive blending and size attenuation. Story chapters scroll over the scene on small cards. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 049 · Pop-up Book

Use it for: Children's publisher product story, a sticky desk scene where a hardcover pop-up book opens, pops up, turns a page and pops up again as the page scrolls  
File: `049-popup-book-scroll.html` · 10 pop-up layers, 1 curling page, ~14k vertices, ~40 draw calls

Build a scroll-driven product story for a children's pop-up book in Three.js. A sticky full-screen canvas shows a hardcover book lying on a lamp-lit wooden desk (canvas wood-grain texture, a lathe mug and pencils), lit by a soft SpotLight with PCF shadows. The cover, with its canvas-painted art, swings open on a hinge group at the spine. Then canvas-illustrated paper layers (sky arch, pine trees and cottage, a fox with a lantern, mushrooms), each a plane with alphaTest cut-outs, a plain paper back and its bottom edge on a hinge, spring upright one after another with an ease-out-back overshoot and cast shadows on the pages. Next they fold flat, a page curls over (a CPU-deformed strip whose bend angle is integrated along its width), and a night spread pops up with emissive windows, flickering paper lanterns and a warm point light. Scroll progress comes from the section's getBoundingClientRect, smoothed with a damped lerp. Narration captions are HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 050 · Orbit to Surface

Use it for: Space startup mission story, a sticky scene that zooms from orbit through the atmosphere to a landing pad as the page scrolls  
File: `050-scroll-planet-zoom.html` · ~43k vertices, 2,400 stars, ~30 draw calls

Build a scroll-driven mission story for a planetary landing startup in Three.js. A sticky full-screen canvas starts in orbit: a procedural desert planet, shaded in a ShaderMaterial with 3D simplex fbm and ridged noise for terrain colors and finite-difference bump lighting, inside an atmosphere shell whose shader intersects the view ray with the planet and the atmosphere to get optical depth (a halo from space, a full sky dome from inside), a drifting cloud shell, a starfield and a sun glare sprite. A lander built from primitives follows the camera along a CatmullRomCurve3 from orbit, glows with a heat shield on entry, fires its engine and settles on a canvas-textured landing pad. Near the ground, a displaced terrain patch wrapped onto the sphere fades its relief in so mesas rise on the hazy horizon. Scroll progress comes from the section's getBoundingClientRect, smoothed with a damped lerp, and chapter cards scroll over the scene. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Cursor Interactions

## 051 · Ribbon Trail

Use it for: Creative studio portfolio hero, glowing ribbons that trail the visitor's pointer behind the intro and the selected work list  
File: `051-cursor-ribbon-trail.html` · 3 ribbons × 96 points (576 vertices), 3 draw calls

Build a creative studio portfolio hero where three glowing ribbons trail the pointer, in Three.js. Use a pixel-unit OrthographicCamera and, per ribbon, a 96-point BufferGeometry triangle strip rewritten every frame: the head chases the pointer with a damped spring, each point eases toward the one ahead, and the strip tapers toward the tail. A ShaderMaterial draws a hot white core in a colored halo with additive blending on a transparent canvas; click or tap cross-fades to another color set, and a ghost pointer draws loops when idle. Headline, buttons and work list stay real HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 052 · Gooey Cursor

Use it for: Playful kids' brand landing page, a gooey product stage next to the headline where the pointer becomes a blob  
File: `052-cursor-metaballs.html` · 9 blobs, 1 quad, 1 draw call

Create a playful kids' slime-brand hero: cream page, headline on the left, and a rounded card on the right where glossy candy blobs float and the pointer becomes a blob that merges with them. Use one full-screen quad and a ShaderMaterial with a signed distance field of nine circles joined by polynomial smooth-min, blending colors by the smin weight, with puffy normals from the SDF gradient, specular and rim light and a soft shadow. Blobs drift on Lissajous paths and lean toward the pointer, click or tap pulses it, and a ghost pointer wanders when idle. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 053 · Ink Trail

Use it for: Art gallery exhibition page, live ink on paper behind the exhibition title, dates and visit buttons  
File: `053-ink-trail.html` · 2 half-res HalfFloat render targets, 2 draw calls per frame (1 simulation pass + 1 display pass)

Build an art gallery exhibition hero where the pointer leaves ink on warm paper, in Three.js. Use two ping-pong half-resolution WebGLRenderTargets holding pigment density and velocity; a ShaderMaterial pass advects them along that velocity plus curl-noise drift, bleeds ink through a paper-fiber noise, dissipates it and stamps a capsule brush along the pointer path. A display pass applies subtractive absorption with darker pooled edges and fades ink under the text. Click or tap drops vermilion, a ghost brush paints when idle, and targets are resized and disposed properly. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 054 · Spotlight Reveal

Use it for: Teaser page for an escape room or mystery launch, a pitch-dark scene that the visitor searches with a flashlight  
File: `054-spotlight-reveal.html` · 1 shadowed SpotLight, 1,400 dust particles, 64 instanced books, about 55 draw calls plus a shadow pass

Build an escape-room teaser hero where the visitor searches a pitch-dark 1920s archive with a flashlight, in Three.js. Model the room from primitives with CanvasTexture wallpaper, a painting, a clock with a swinging pendulum and an InstancedMesh bookshelf, plus a painted wall clue. Light it almost only with a SpotLight near the camera using a canvas cookie map and PCF shadows, aimed where the pointer ray meets the room. Dust motes in a Points shader glow only inside the cone. Click or tap switches spot and flood, and a ghost searcher visits the clues when idle. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 055 · Repel Field

Use it for: Design studio homepage hero, a sunflower disc of particles beside the headline that parts around the pointer and springs back  
File: `055-repel-particles.html` · Up to 12,000 particles (3,000 on phones), 1 draw call

Build a bold design-studio hero on a cobalt background with a large sunflower disc of white particles beside the headline, in Three.js. Place about 12,000 points on a phyllotaxis spiral in pixel space under an OrthographicCamera and draw them as one THREE.Points with a ShaderMaterial. Each particle has a home position and a damped spring; the pointer repels particles so the disc parts around it and springs back, and displaced particles grow and turn yellow. Click or tap sends a shockwave ring, the disc slowly rotates, and a ghost pointer sweeps through it when idle. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 056 · Iris

Use it for: Optics or biotech product hero, a close-up procedural eye that tracks the visitor inside thin HUD measurement rings  
File: `056-iris-watch.html` · 1 eyeball (12,500 vertices), 2 eyelids with 96 lashes, 8 HUD line objects, about 16 draw calls

Create a hero for a contactless eye-scanner brand with a close-up procedural eye that follows the cursor, in Three.js. In a ShaderMaterial, refract the view ray through the cornea onto a recessed iris plane for parallax, build iris fibers, crypts and a limbal ring from 3D noise around a dilating pupil, plus sclera veins and a softbox catchlight. Sphere-cap eyelids with lashes blink, follow the gaze and cast occlusion. Spring saccades move the eye, a ghost target makes it glance around when idle, tapping triggers a pupil reflex, and thin HUD rings and HTML readouts frame it. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 057 · Ball Pit

Use it for: Kids' party venue homepage hero, a glossy ball pit filling the bottom of the section that visitors can stir  
File: `057-ball-pit.html` · Up to 160 balls in 1 instanced draw call (about 70k vertices), 1 shadow-casting light

Build a sunny hero for a kids' party venue with a ball pit filling the bottom of the section, in Three.js. Render about 150 glossy balls as one InstancedMesh with instance colors, a RoomEnvironment PMREM and a shadow-casting DirectionalLight, catching shadows on a transparent ShadowMaterial wall over the CSS background. Step simple sphere physics in JavaScript: gravity, sphere collisions with restitution, walls and floor friction. The pointer is a kinematic collider that pushes balls, click or tap tosses them, they rain in on load, and a ghost hand stirs the pit when idle. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 058 · Paint Splats

Use it for: Paint and home decor brand hero, a wall the visitor splats with the brand's colors around a paint-chip card  
File: `058-paint-splats.html` · 2 half-res render targets, up to 8 splats per frame, 2 draw calls per frame

Build a paint-brand hero where a chalk-white wall gets splattered with the brand's colors around a paint-chip card, in Three.js. Keep paint in two ping-pong HalfFloat WebGLRenderTargets (color plus thickness); a ShaderMaterial pass stamps procedural splats with spikes and droplets from uniform arrays, lets thick paint drip and fades it, and a display pass shades glossy relief from the thickness gradient. Moving the pointer flicks drops, click or tap throws a splat, HTML swatch buttons pick the color, a ghost splats the wall when idle, and the targets are resized and disposed properly. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 059 · Sequin Wall

Use it for: Fashion collection landing block, a reversible sequin wall next to the campaign copy that reveals a hidden word when brushed  
File: `059-sequin-wall.html` · Up to 4,200 sequins × 30 vertices in 1 instanced draw call (about 126k vertices), 90 glints

Build a fashion-collection hero with a copy panel beside a wall of reversible sequins, in Three.js. Use one InstancedMesh of a cupped two-sided disc hinged at its top, in overlapping staggered rows, with a MeshStandardMaterial patched via onBeforeCompile: silver front, per-instance back color, rose gold or black where a hidden canvas word is sampled. Light it with a RoomEnvironment PMREM, a pointer-following point light and twinkling glint Points. Brushing flips sequins on damped springs and they ripple back later, click or tap flips a burst, and a ghost brush reveals the word when idle. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 060 · Jelly Logo

Use it for: Candy and snack brand homepage hero, the brand's gummy star mark as a wobbly 3D jelly above the headline  
File: `060-jelly-logo.html` · 1 jelly mesh (about 16k vertices), 1 backdrop plane, transmission pass, 3 draw calls

Build a candy-brand hero whose logo is a translucent gummy star that wobbles when hovered or tapped, in Three.js. Reshape a vertex-merged SphereGeometry into a puffy star and shade it with MeshPhysicalMaterial transmission, attenuation and clearcoat over a striped canvas backdrop it refracts. Patch the vertex shader with onBeforeCompile so pokes send decaying ripples along the normals with analytic normal correction, and drive squash and tilt with springs. Raycast hover makes small pokes, a click or tap squishes it, a ghost finger pokes it when idle, and it sits over an HTML slot above the headline. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Cards & Galleries

## 061 · Wave Cards

Use it for: Blog or portfolio index, a grid of article cards whose cover images ripple on hover  
File: `061-hover-wave-cards.html` · 6 planes x 1,089 vertices, 6 draw calls, 1 canvas

Build a blog index card grid where each card's cover image is a Three.js plane kept pixel-aligned with its HTML thumbnail: one transparent canvas in a sticky viewport layer, a PerspectiveCamera where one unit equals one CSS pixel, and getBoundingClientRect read every frame. A ShaderMaterial cover-fits a CanvasTexture, rounds the corners and, on hover, focus or tap, sends a circular wave through the 32x32 vertices with a slight RGB split; cards also ripple once when they scroll into view. Paint the covers on 2D canvases as stand-ins for the site's real images and keep them as the no-WebGL fallback; titles, excerpts and filter chips stay real HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 062 · Carousel Ring

Use it for: Portfolio "selected work" section, a 3D ring of project cards with a caption and prev/next controls  
File: `062-carousel-ring.html` · 10 cards + 10 reflections + floor glow, 544 vertices per card, 21 draw calls

Create a "selected work" carousel for a studio portfolio in Three.js: ten portrait project cards stand on a ring, each PlaneGeometry bent onto the cylinder, with mirrored reflection copies fading into a dark floor. Paint the covers on 2D canvases (generative posters with invented client names, stand-ins for the real case-study images); a ShaderMaterial rounds the corners, dims cards as they turn away and shows a dark back on back faces. Drag to spin with inertia and snap (touch-action: pan-y), click a card, or use real HTML prev/next buttons and arrow keys; an HTML caption updates for the front card. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 063 · Infinite Canvas

Use it for: Photographer portfolio home page, a full-bleed endless wall of frames you drag around, with a lightbox  
File: `063-infinite-drag-gallery.html` · Up to 120 instances x 81 vertices, 1 draw call, 1 atlas texture (20 images)

Build an endless drag-around wall for a photographer's portfolio in Three.js. Paint twenty generative landscape "photos" (stand-ins for the real images) into one canvas atlas and draw every frame in one draw call with InstancedBufferGeometry and a ShaderMaterial under a pixel-sized OrthographicCamera: the vertex shader wraps each instance with mod(), staggers columns, picks the atlas image per world cell, enlarges the hovered frame and adds barrel distortion while you fling. Drag with inertia (touch: horizontal only, touch-action: pan-y), use arrow keys, or let it drift with a pause button; clicking a frame opens an HTML dialog lightbox. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 064 · Curved Gallery

Use it for: Museum or exhibition page, a virtual walk along a curved gallery wall with wall labels  
File: `064-curved-gallery.html` · 9 paintings + wall + floor, 11 draw calls, 1,062 vertices

Create a virtual exhibition for a museum website in Three.js: nine framed paintings hang inside a curved gallery wall that the visitor slides along. Bend every PlaneGeometry onto the cylinder, paint the artworks with their frames on 2D canvases (stand-ins for the real collection images), and bake spotlight pools and frame shadows into one wide wall CanvasTexture; a ShaderMaterial adds a picture light and dims off-centre works, and a plank floor turns with the wall. Drag with inertia and snap (touch-action: pan-y), sideways trackpad scroll, arrow keys, a click, HTML prev/next buttons or a range slider; the HTML wall label follows the centred work. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 065 · Displacement Slider

Use it for: Fashion lookbook hero, a full-height image slider with an editorial caption panel  
File: `065-displacement-slider.html` · 1 quad, 1 draw call, 6 canvas textures

Build a fashion lookbook slider in Three.js for the right half of a split editorial hero. Paint five stylised campaign looks on 2D canvases (stand-ins for the brand's real photos) plus a blurred noise displacement map. One quad with a ShaderMaterial cover-fits the images and blends them through the displacement map, pushing the old look sideways and the new one in with a soft chromatic seam; the idle slide breathes with a slow zoom and the pointer adds parallax. Real HTML prev/next buttons, dots, arrow keys, a horizontal swipe (touch-action: pan-y) and a pausable autoplay drive it and update the HTML caption. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 066 · Flip Book

Use it for: Catalogue or magazine page, an interactive printed catalogue with a table of contents  
File: `066-page-flip-book.html` · 6 sheets x 98 vertices + shadow plane, 7 draw calls, 12 page textures

Make an interactive flip-book catalogue for a kitchenware brand in Three.js. Six sheets, each a PlaneGeometry with 48 segments, are bent in a ShaderMaterial vertex shader along a circular arc whose spine angle lags the edge, so pages lift, curl and land; gl_FrontFacing picks the front or back CanvasTexture, and the shader shades the curl, the gutter and a moving shadow on the pages below. Paint the twelve pages on 2D canvases (stand-ins for the real catalogue artwork). Click or drag a page (touch-action: pan-y), or use HTML prev/next buttons, arrow keys or the HTML contents list; when idle the corner peels gently. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 067 · Polaroid Table

Use it for: Wedding or event photographer's portfolio, a "recent weddings" section styled as prints scattered on a table  
File: `067-polaroid-scatter.html` · 14 cards + 14 contact-shadow planes + table, up to 29 draw calls, 116 vertices

Create a "recent weddings" section for a wedding photographer in Three.js: fourteen instant prints lie scattered on a walnut table. Paint each print on a 2D canvas (white frame, film-graded generative wedding scene, handwritten caption; stand-ins for the real photos) as a CanvasTexture on MeshStandardMaterial, with blurred contact-shadow planes that grow as cards lift and a ShaderMaterial table with drifting window light. Hover lifts a card, dragging slides it (touch-action: pan-y), and a click flies it to the camera with an eased position and quaternion tween while the rest dim; HTML caption, prev/next/close buttons, Escape and a Shuffle button. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 068 · Cover Flow

Use it for: Independent record label "new releases" section, album covers in a cover-flow carousel with a release panel  
File: `068-cover-flow.html` · 12 covers + 12 reflections, 24 draw calls, 96 vertices

Build a "new releases" section for an independent record label in Three.js as a classic cover-flow: twelve album covers in a row, the centre one facing the viewer, the others turned and stacked toward the edges with faded mirror reflections on a glossy floor, drawn in painter's order. Paint each cover on a 2D canvas with its own design language and invented artists (stand-ins for the real artwork). Transforms are a smooth function of each cover's offset from an eased scroll value. Drag with inertia (touch-action: pan-y), trackpad, arrow keys, a click or HTML prev/next buttons; an HTML panel shows artist, tracklist and buy links. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 069 · Pixel Reveal

Use it for: Design studio "selected projects" page, project images resolve from pixel blocks as they scroll into view  
File: `069-pixel-reveal-gallery.html` · 8 planes x 4 vertices, 8 draw calls, 1 canvas

Build a "selected projects" grid for a design studio where every project image is a Three.js plane that resolves from pixel blocks as it scrolls into view. Planes in one sticky canvas are placed from each image slot's getBoundingClientRect under a camera where one unit is one CSS pixel. A ShaderMaterial cover-fits a CanvasTexture; when an IntersectionObserver fires, 64-pixel blocks pop in with an accent-blue flash, then halve step by step down to sharp pixels while colour quantisation relaxes. Hover or focus adds a pixel lens. Canvas-painted images stand in for the real case studies and remain the no-WebGL fallback. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 070 · Foil Card

Use it for: Collectible card shop product page, the featured card shown as a tilting foil card next to the buy box  
File: `070-holo-trading-card.html` · 3 planes (front, back, shadow), 3 draw calls, 12 vertices, 6 canvas textures

Create the product hero for a trading-card shop in Three.js: one foil card tilts toward the pointer beside an HTML buy box. Paint the layers on 2D canvases (volcanic background, transparent phoenix, frame with rules text, foil mask, card back; stand-ins for real card scans) and combine them in one ShaderMaterial: background and art shift against the tilt for parallax, and the mask places three switchable view-dependent finishes (rainbow holo, gold etched, cosmos) under a pointer glare, with SDF rounded corners. A back plane, a moving shadow and idle sway complete it; HTML radios switch the finish, a Flip button turns it, and touch tilts with touch-action: pan-y. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Data & SaaS Visuals

## 071 · Network Globe

Use it for: Global SaaS or edge-network landing page, beside the headline as proof of worldwide coverage  
File: `071-globe-arcs.html` · 7,512 land dots, 12 arcs merged into 1 mesh, 9 region markers, 5 draw calls

Build a dotted network globe for an edge-hosting SaaS hero in Three.js. Keep only Fibonacci-sphere points where 3D value noise says land, so continents are procedural and fictional (no image), drawn as round Points on a fresnel-rimmed sphere with an additive atmosphere. Read fictional regions and routes from mount() options, join them with great-circle TubeGeometry arcs merged into one mesh with a travelling-dash shader, and pulse a ring on each region. Region names are HTML buttons placed with Vector3.project; hover, focus or tap highlights their routes and turns the globe toward them. Drag spins it with inertia; idle, it rotates slowly. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 072 · 3D Bar Chart

Use it for: Analytics product landing page, the hero chart card under the headline  
File: `072-bar-chart-3d.html` · 24 bars in 1 instanced draw call, 5 tick gridlines on 2 walls, 4 draw calls plus 1 shadow pass

Build a 3D grouped bar chart card for a light analytics SaaS hero in Three.js. Read a small fictional dataset (months, three channels) from mount() options and draw it to scale: one InstancedMesh of boxes on a rounded tick scale, hairline gridlines on two walls, a ShadowMaterial floor and colorblind-checked per-instance colors. Bars grow in with a staggered ease. Ticks, labels, legend and tooltip are HTML placed with Vector3.project; hovering, tapping or arrow-keying a bar raycasts it, lightens it and shows its value and monthly change. Legend buttons isolate a channel and a hidden table repeats the data. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 073 · Integration Graph

Use it for: Integrations or marketplace page, the hero visual that shows every connector around the product  
File: `073-network-graph.html` · 23 nodes in 1 instanced draw call, 34 links, 68 pulse points, 3 draw calls

Build a force-directed 3D integration graph for a workflow SaaS integrations page in Three.js, dark graphite theme. Read fictional connectors (name, category, daily syncs) and links from mount() options and run a small spring-and-repulsion simulation, pre-settled so the first frame is laid out, hub in the centre. Nodes are one InstancedMesh with a fresnel ShaderMaterial, colored by category, sphere area matching daily syncs; links are a dynamic LineSegments buffer with Points pulses flowing to the hub. Names are HTML labels placed with Vector3.project. Tap a node for a detail card, drag a node to pull the graph, drag empty space to rotate. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 074 · Data Center

Use it for: Cloud hosting or infrastructure landing page, the hero visual beside the headline  
File: `074-server-racks.html` · 24 racks, 240 servers, 480 LEDs in 3 instanced draw calls, 6 draw calls total

Build a 3D data hall for a cloud hosting hero in Three.js, light grey theme with dark racks. Read fictional rack loads (three rows of eight) from mount() options. Racks, servers and LEDs are three InstancedMeshes, and an LED ShaderMaterial blinks each instance. Lit servers per rack match its load, racks at 85% or more glow amber, and a rack in maintenance shows one slow red LED. Add a canvas-textured raised floor, cable trays and fog. Row names and the tooltip are HTML placed with Vector3.project; hovering or tapping a rack shows its load and status. The camera drifts and follows the pointer. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 075 · Isometric Metrics

Use it for: Urban data or proptech startup landing page, a feature section that shows a metric per city block  
File: `075-isometric-city-stats.html` · 32 district blocks and 48 cars in 2 instanced draw calls, 4 draw calls total

Build an isometric city-block chart for an urban data startup in Three.js, warm cream theme. Read a fictional district grid with three metrics from mount() options and draw each district as one InstancedMesh box under an isometric OrthographicCamera: height is linear to the value, color follows a single-hue sequential ramp with an HTML gradient legend. Segmented buttons switch the metric and heights ease to the new values. The highest block gets an HTML label placed with Vector3.project; hovering or tapping a block raycasts it and shows name, value and rank. Small instanced cars drive the streets and the camera sways gently. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 076 · Donut Chart

Use it for: Personal finance or budgeting app landing page, an app-preview card that shows monthly spending  
File: `076-donut-chart-3d.html` · 6 extruded segments, about 17,500 vertices, 7 draw calls

Build a 3D donut chart card for a personal finance app landing page in Three.js, light theme. Read a fictional spending breakdown (six categories) from mount() options and build each segment as an ExtrudeGeometry annulus sector whose angle is proportional to its amount, with thin gaps, a colorblind-checked palette and a canvas contact shadow. Segments rise in on load. An HTML legend lists amounts and shares; hovering, focusing or tapping a row or a segment (Raycaster) pops it outward and updates an HTML center label placed with Vector3.project. Large segments carry percentage labels, and the donut tilts toward the pointer. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 077 · Ribbon Chart

Use it for: Investment platform annual report or performance page, the headline chart of the section  
File: `077-ribbon-line-chart.html` · 3 ribbons of 21 points, 6 ribbon meshes, 5 draw calls plus crosshair

Build a 3D ribbon line chart for an investment platform's annual-report section in Three.js, deep navy theme, serif headline. Read fictional quarterly index values for three portfolios (all starting at 100) from mount() options and draw them to scale on one axis: each series is a BufferGeometry ribbon (top strip plus a curtain fading to the floor) at its own depth, with hairline gridlines. A ShaderMaterial clips by x so ribbons draw in. Ticks and end values are HTML placed with Vector3.project. Moving or tapping snaps a crosshair to the nearest quarter with a tooltip; arrow keys step through quarters. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 078 · Hex Map Pings

Use it for: Logistics or last-mile delivery platform, a full-bleed "live operations" hero behind a copy card  
File: `078-hex-map-pings.html` · 230 hex tiles, 6 hub pillars, 48 ping rings, 3 instanced draw calls

Build a hex-tile city map for a last-mile delivery hero in Three.js, light theme, behind a floating copy card. Generate a fictional metro area from axial hex coordinates with a noise coastline and a bay, drawn as one InstancedMesh of six-sided cylinders. Read fictional hubs (orders per hour, couriers) from mount() options: hub pillars are proportional to orders, nearby tiles take a neutral-to-orange demand tint, and delivery pings spawn near hubs weighted by orders as instanced rings whose age attribute drives a fading ripple. Hub labels are HTML buttons placed with Vector3.project with tooltips, and a counter ticks up per ping. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 079 · Data Pipeline

Use it for: ETL or data-platform landing page, a full-width "how data flows" section under the hero copy  
File: `079-pipeline-flow.html` · 9 nodes, 8 tubes, 2,148 flow particles (1 per 25 rows/s), 27 draw calls

Build a 3D data-pipeline diagram for an ETL platform page in Three.js, dark charcoal theme. Read fictional source, transform and destination nodes plus edge throughput from mount() options. Nodes are RoundedBoxGeometry blocks in columns (rows on portrait screens); edges are fresnel glass TubeGeometry curves whose radius grows with the square root of throughput. One Points cloud flows through the tubes from sampled curve tables, one particle per 25 rows per second, colored by source so the mix shows after the join. Node labels are HTML buttons placed with Vector3.project; hovering or tapping a node or tube highlights its flow. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 080 · Shield Scan

Use it for: Cybersecurity SaaS landing page, the centered hero visual under the headline  
File: `080-security-shield-scan.html` · 1 extruded shield, 4 data arcs, 72 threat particles, 10 draw calls

Build a shield-scan hero for a cybersecurity SaaS in Three.js, near-black green theme. Extrude a shield Shape and give it a ShaderMaterial with a glowing hex grid and a scanning beam that lights the cells it passes, plus an additive beam plane. Read fictional threats blocked per category from mount() options and draw them as TorusGeometry arcs around the shield, each angle proportional to its count. Threat Points drift in and flash their arc at the ring. Category callouts are HTML buttons placed with Vector3.project that highlight their arc; clicking the shield runs a rescan and updates a status chip. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# UI & Micro-interactions

## 081 · Morph Loader

Use it for: Full-page preloader for a studio portfolio that counts to 100%, then hands its shape off to the hero  
File: `081-morph-loader.html` · 1 sphere of 19,481 vertices + 1 ring of 2,313 vertices, 2 draw calls

Build a page preloader for a brand studio portfolio in Three.js. A dark overlay shows a large HTML percentage counter (a progressbar with aria-valuenow) while a glossy coral shape morphs between a rounded cube, a twisted flower, an octahedron and a wobbling sphere: one SphereGeometry displaced in a ShaderMaterial vertex shader, with normals recomputed from neighbouring points, circled by a thin TorusGeometry ring that fills with progress. At 100% the overlay wipes up with a CSS clip-path and the shape flies onto an HTML anchor in the hero, where it keeps morphing, tilts toward the cursor and morphs again on click. A Replay intro button replays it all in about 2.5 seconds. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 082 · Noise Transition

Use it for: Page-to-page transition for a multi-page studio site, plus the WebGL artwork window on each page  
File: `082-noise-page-transition.html` · 2 quads (4 vertices each), up to 2 draw calls per frame

Create a page transition for a small architecture studio site in Three.js. A fixed, click-through canvas sits above the page. On a nav click, a full-screen ShaderMaterial quad sweeps an accent band and then the destination page color diagonally across the screen with fractal-noise edges, swaps the HTML page while it is covered, and sweeps off. The same renderer draws each page's artwork into an empty HTML placeholder with setViewport and setScissor from getBoundingClientRect: a dusk skyline in an arch and a moonlit skyline in a circle, with drifting haze and pointer parallax. Links use aria-current, an aria-live announcement and focus on the new heading. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 083 · 3D Theme Toggle

Use it for: Light/dark theme switch on a smart-home app landing page that relights its own 3D scene and recolors the whole page  
File: `083-toggle-switch-3d.html` · 6 meshes, about 26k vertices, 1 shadow map, 7 draw calls

Build a physical light/dark theme switch for a smart-home app landing page in Three.js. A small canvas inside a real HTML button with aria-pressed shows a rounded plate (RoundedBoxGeometry), a pill track and a beveled key (ExtrudeGeometry) with canvas-drawn sun and moon icons. Clicking slides the key with a springy overshoot and a press dip, swings a shadow-casting DirectionalLight from a warm sun angle to a cool moon angle, fades the HemisphereLight, materials and a status LED, and flips the page's CSS custom properties so the whole page changes theme. The switch tilts toward the pointer and an aria-live line announces the theme. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 084 · Success Burst

Use it for: Beta waitlist signup card: confirms a successful submit with a 3D checkmark and a particle burst  
File: `084-success-burst.html` · 180 instanced crystals + 6 meshes, about 11k vertices, 7 draw calls

Create a success animation for a beta waitlist signup form in Three.js. A small transparent canvas above the form shows a glossy badge: a dark disc in a lime TorusGeometry ring, lit by a RoomEnvironment PMREM, with 180 instanced crystals (InstancedMesh with instance colors) orbiting it. When the HTML form submits (preventDefault, email validation), the disc pops in with an elastic scale and turns lime, a TubeGeometry checkmark draws on through setDrawRange, a ring shockwave fades out and the crystals burst outward with drag and gravity. An aria-live message confirms, and a "Use a different email" button reverses it and gathers the crystals back. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 085 · Lost in Space 404

Use it for: 404 error page of a developer platform: floating voxel "404", drifting debris, a search box and ways back  
File: `085-lost-404.html` · 47 voxel blocks + 46 rocks (2 instanced draws), 1,400 stars, about 89k vertices, 5 draw calls

Make a "lost in space" 404 page for a developer platform in Three.js. Build the number 404 from 47 rounded voxel blocks (one InstancedMesh of RoundedBoxGeometry laid out from a 5×7 bitmap font, peach-to-coral instance colors) floating in zero gravity, each bobbing on its own phase, among instanced faceted rocks, a ringed planet with canvas textures and a Points starfield, with camera parallax toward the pointer. Clicking empty space or a "Give it a nudge" button knocks the blocks apart on damped springs. The 404 sits on an empty HTML placeholder measured with getBoundingClientRect; the heading, a search form with an aria-live result and the links are real HTML. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 086 · Like Burst

Use it for: Like button on a post card in a maker community social app: an extruded 3D heart that pops with a burst of tiny hearts  
File: `086-heart-like-burst.html` · 2 hearts + 14 instanced mini hearts + 10 instanced dots, about 23k vertices, 5 draw calls

Create a 3D like button for a social app post card with Three.js. Inside a real HTML button with aria-pressed, a click-through canvas about 200 px square shows an extruded heart built from bezier Shape curves: an outline heart (the Shape with a heart-shaped hole) when not liked, and a glossy pink MeshPhysicalMaterial heart lit by a RoomEnvironment PMREM when liked. Liking pops it with an overshooting spring and a full turn, fades out a RingGeometry shockwave and fires ten dots and fourteen instanced mini hearts; unliking shrinks it back. Double-tapping the photo also likes the post, and the count and an aria-live message update. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 087 · Flip Countdown

Use it for: Product launch page countdown to the opening of pre-orders, with a notify-me form  
File: `087-flip-countdown.html` · 8 cards (16 static + up to 16 flap quads), 8 RoundedBox backs, 4 labels, 6 colon dots, 34 to 50 draw calls

Build a 3D flip-clock countdown for a camera launch page in Three.js. Each of eight digit cards has a static top half, a static bottom half and a hinged flap Group showing the old digit's top on its front and the new digit's bottom on its back, falling 180° with an accelerating ease whenever a digit changes. All halves share one canvas-drawn digit atlas through a ShaderMaterial that picks the cell and half, rounds the card corners and shades the falling flap. Add RoundedBoxGeometry backs, canvas labels and blinking colons, switch to a 2×2 grid on phones, and count down to a date computed from page load, mirrored in a hidden role="timer" text. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 088 · Liquid Button

Use it for: Call-to-action buttons on a sparkling-drink product page, filled with liquid that rises and sloshes  
File: `088-liquid-button.html` · 2 button canvases, 1 quad each, 1 draw call per button

Create a liquid-filled call-to-action button for a sparkling water product page with Three.js. A button-sized canvas inside each HTML button, behind its label, renders one full-size quad with a ShaderMaterial: a liquid surface made of a fill level, a tilt and travelling sine waves, a bulge under the pointer, a meniscus highlight, a gradient body and procedural rising bubbles. Springs drive the level (low when idle, nearly full on hover or focus, overflowing on click), the slosh tilt (kicked by horizontal pointer speed) and the wave amplitude. Clicking adds to the cart, swaps the label, updates an aria-live message and drains back after two seconds. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 089 · Progress Ring

Use it for: Reading-progress indicator and back-to-top button on a long engineering blog article  
File: `089-reading-progress-ring.html` · 1 torus (3,225 vertices) + 1 bead, 2 draw calls, 76 px canvas

Make a 3D reading-progress ring for a long engineering blog article with Three.js. A fixed back-to-top button holds a 76 px canvas with a glossy TorusGeometry whose ShaderMaterial computes each vertex's angle around the ring and paints the part below the reading progress with a saffron-to-coral gradient and the rest as a pale track, with diffuse, specular and fresnel lighting and a small bead on the leading edge. The value eases toward the scroll position on a spring, scroll speed wobbles the ring, and finishing triggers a glow pulse and a check mark. The percentage and aria-label are real HTML, and clicking scrolls back to the top. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 090 · Cookie Crumble

Use it for: Cookie consent banner on a bakery website: the 3D cookie crumbles when you accept, or loses one bite for essentials only  
File: `090-cookie-consent-crumble.html` · 6 wedges + 12 chocolate chunks + 70 instanced crumbs, about 16k vertices, 19 draw calls

Create a playful cookie consent banner for a bakery website with Three.js. A transparent canvas over the HTML dialog draws a 3D cookie on an empty placeholder measured with getBoundingClientRect. Build it from six pre-fractured ExtrudeGeometry wedges that share jagged crack lines and a wavy rim, with canvas-drawn color and bump maps and small chocolate chunks parented to each wedge. Accept all shakes it, then the wedges tumble apart under gravity while 70 instanced crumbs burst out; Essentials only knocks off one wedge like a bite. The banner slides away, an aria-live message confirms the choice, and a Cookie settings button brings it back with a fresh cookie. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

---

# Ambient & Brand

## 091 · Monogram Spin

Use it for: Luxury brand intro or about page, a metal monogram above the brand statement  
File: `091-monogram-logo-spin.html` · 5 extruded meshes, about 14k vertices, 5 draw calls

Build a brand intro section for a luxury leather maison in Three.js: an invented "VH" monogram drawn with THREE.Shape paths (ring with a hole, H, V, two diamonds, no fonts), extruded with bevels into brushed metal using MeshPhysicalMaterial with anisotropy, a canvas streak roughnessMap, a PMREM RoomEnvironment and an orbiting warm key light. It spins in on load, then sways; the cursor tilts it, dragging spins it with inertia, and a Replay button restarts the intro. Headline and buttons stay real HTML below on a dark warm background. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 092 · Footer Horizon

Use it for: Site footer for a space or connectivity company, behind the link columns, newsletter form and legal line  
File: `092-footer-starfield.html` · 2,400 stars + 1 quad, 2 draw calls

Create a footer background for a satellite connectivity startup in Three.js. Behind the link columns, newsletter form and legal line, draw twinkling stars (THREE.Points with a ShaderMaterial, per-star size and phase attributes, three depth layers) and a planet edge rising from the bottom on a full-size quad shader: dark night side with city lights, thin bright limb, rim glow shifting from teal to amber where the sun rises, and a blinking satellite. The pointer adds star parallax and slides the sunrise. Keep the legal line on the dark planet body. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 093 · Shoreline Footer

Use it for: Beach resort or hospitality site footer, the sea and sand behind the newsletter, link columns and legal line  
File: `093-shoreline-footer.html` · 1 quad, 1 draw call, 8 ripple slots

Create a beach resort footer in Three.js whose background is a beach seen from above, on one full-size quad ShaderMaterial: deep teal water fading to turquoise shallows, crests rolling in sync with the swash, waves washing up a wobbly fbm shoreline with a lacy Voronoi foam edge and caustics, and darker wet sand left behind as the water recedes and dries. Dry sand gets grain, wind ripples and pebbles. Pointer moves and taps drop ripple rings. Put the brand and newsletter in white over the sea and the link columns and legal line on dry sand, placing the shoreline from the columns element. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 094 · Fireflies

Use it for: Camping or outdoor brand site footer, a summer-night meadow behind the newsletter, link columns and legal line  
File: `094-fireflies-footer.html` · up to 2,100 grass blades (25k vertices) + 220 fireflies, 3 draw calls

Create a footer background for a camping gear brand in Three.js: a summer night meadow with fireflies, using an OrthographicCamera in CSS pixels. A full-size quad shader paints a dusk sky with stars, a warm horizon glow and a pine treeline. Three rows of grass silhouettes are one InstancedMesh of tapered blades whose ShaderMaterial sways them in layered wind and parts them around the pointer. About 220 fireflies are THREE.Points whose vertex shader moves them on wandering paths and blinks them with additive glow, layered between the grass rows. The cursor draws fireflies close and a tap sends a wave of light through the swarm. Footer text sits in the sky, the legal line on the dark ground. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 095 · Windswept Tree

Use it for: Garden or eco brand banner, a painterly tree beside the headline and tree-planting call to action  
File: `095-windswept-tree.html` · 2,600 leaf cards + 160 loose leaves + about 85 tapered branches, 4 draw calls

Build a banner for a tree-planting eco brand in Three.js with a painterly, windswept tree beside the headline. Grow trunk and branches recursively from CatmullRomCurve3 paths into one tapered-tube BufferGeometry with banded, brushy shading. The crown is about 2,600 camera-facing leaf cards in one InstancedBufferGeometry, textured from a canvas atlas of bristle brush strokes and tinted by a baked light term, sunlit on top and deep green inside. One vertex-shader wind function bends branches and leaves by distance from the root, with rolling gusts. Loose leaves simulated on the CPU blow off the crown and fade before they reach the copy. Sweeping the pointer whips up a gust that way and a tap releases a strong one. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 096 · Lava Lamp

Use it for: Retro brand landing page, a warm lava-lamp background behind the headline, menu cards and order button  
File: `096-lava-lamp-bg.html` · 1 quad, 1 draw call, 10 blobs + 1 pointer blob + 4 tap blobs

Create a retro 70s page background for a soda bar in Three.js: slow lava-lamp blobs. Render one full-size quad with a ShaderMaterial that evaluates a 2D signed distance field of ten circles joined with a polynomial smooth minimum, so blobs stretch, merge and pinch apart as they rise and sink on sine paths. Shade it like wax: an orange-to-magenta gradient by height, an inner highlight from the SDF gradient, a darker rim and a warm glow into the plum background, plus grain and a vignette. The pointer acts as an extra blob that pulls the wax toward it, and a tap drops a new blob that rises from the cursor. Headline, menu cards and buttons stay real HTML on top. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 097 · Snowfall Overlay

Use it for: Holiday promotion overlay over a whole online shop page, with an on/off toggle  
File: `097-snowfall-overlay.html` · up to 2,600 flakes (density scaled to the viewport), 1 draw call

Add a holiday snowfall overlay to a whole online shop page with Three.js. Use a fixed, full-viewport canvas with pointer-events: none so every link, button and form still works and the page scrolls normally. Draw up to 2,600 snowflakes (scaled to viewport area) as THREE.Points at three depths, moved entirely on the GPU by a ShaderMaterial (fall speed by size, sway, wrap-around), with soft round flakes, six-armed crystals among the near ones, and the nearest flakes faded so they never hide text. Scrolling lifts the snow and the pointer pushes nearby flakes aside. A visible Snow switch in the header stops rendering and hides the canvas, remembered in localStorage. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 098 · Sakura Petals

Use it for: Japanese restaurant spring promotion, cherry blossom petals drifting over the whole page with an on/off switch  
File: `098-sakura-overlay.html` · up to 420 petals (density scaled to the viewport), 1 draw call

Add falling cherry blossom petals over the whole page of a Japanese restaurant's spring menu with Three.js. Use a fixed, full-viewport canvas with pointer-events: none so the page scrolls and every link and form works. Build one notched sakura petal from a THREE.Shape, cup it, and draw up to 420 (scaled to viewport area) with one InstancedBufferGeometry whose vertex shader gives each petal its own fall speed, sway and 3D tumble around a random axis, shaded white at the base to pink at the tip with a glint as it turns. An OrthographicCamera in CSS pixels spreads them over any screen. Sideways pointer movement stirs a breeze that carries the petals. A visible Petals switch in the header turns the overlay off. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 099 · AI Orb

Use it for: AI assistant product page, the assistant's animated mark above a prompt box  
File: `099-ai-orb-mark.html` · 1 orb (10,242 vertices) + 1 halo quad + 600 particles, 3 draw calls

Build the hero of an AI voice assistant page in Three.js around a glowing orb brand mark: an IcosahedronGeometry with a ShaderMaterial that displaces vertices with 3D simplex noise, fills the inside with swirling bands of three brand colors and adds a fresnel rim glow. An additive halo and a ring of orbiting THREE.Points breathe with it. The orb listens: hovering or tapping it (Raycaster) or focusing the prompt box raises a smoothed energy value that speeds the noise, swells the displacement, brightens the rim and switches a status label from Tap to talk to Listening; typing pulses it. Headline, prompt box and buttons stay real HTML on a light background. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.

## 100 · Zen Sand

Use it for: Wellness spa landing page, a raked sand garden beside the booking copy  
File: `100-zen-sand-ripples.html` · 1 sand plane (65k vertices) + 3 stones, 512² rake buffer, 6 draw calls

Create a wellness spa hero in Three.js with a zen sand garden the visitor can rake. Displace a subdivided PlaneGeometry in the vertex shader with a height field: raked lines, rings around three LatheGeometry stones with contact shadows, and a rake layer in a float render target. Dragging paints five-tine grooves into that target with a ping-pong ShaderMaterial pass along the stroke, and the grooves relax over a minute. Shade the sand with normals from height derivatives, a warm low sun with a slow drift, fine grain and edges that fade into the page. Headline and booking buttons stay real HTML on a light background. Make it website-ready: mount it into a container element with a ResizeObserver, cap the pixel ratio, pause rendering when it is off-screen or the tab is hidden, show a still frame for prefers-reduced-motion, and return a destroy() function that cleans everything up. One HTML file, Three.js from a CDN import map, no external assets.
