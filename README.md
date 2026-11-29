# Three.js Website Effects: 100 effects

One hundred Three.js effects, each built as a real website section and saved as a single HTML file.
Three.js 0.186.1 loads from the jsDelivr CDN through an import map, so you only need a browser and an internet connection.

## Start here
Live demo of all 100: https://jerrypm.github.io/threejs-100-website-effects/

Open `index.html` to browse all 100 with their prompts and code, or double-click any numbered file to run one effect.

## Run a file
1. Double-click it (Chrome, Edge, Firefox).
2. Or serve the folder while you edit:

       npx serve .
       # or
       python3 -m http.server 8000

   then open http://localhost:8000/001-aurora-gradient-hero.html
   (VS Code: the Live Server extension does the same and reloads on save.)
3. Or paste the whole file into the HTML panel of CodePen or JSFiddle.

## Put an effect in your website
All Three.js code in each file lives in `mount(container, options)`. It sizes itself to the container
with a ResizeObserver, pauses when off-screen or when the tab is hidden, shows a still frame when the
visitor prefers reduced motion, and returns `destroy()`.

1. Copy the `<script type="importmap">` and the `<script type="module">` from the file into your page
   (with a bundler: `npm install three`, put the module code in a .js file and drop the import map).
2. Give the target element a size (for a background: `position:absolute; inset:0` inside a
   `position:relative` section).
3. Call `const fx = mount(element)`; call `fx.destroy()` when the component unmounts
   (React/Next.js: inside `useEffect` and its cleanup).

## If an effect stays blank
- Check your internet connection (Three.js comes from the CDN).
- Check WebGL 2 at https://get.webgl.org/webgl2/
- If your browser blocks scripts from files opened from disk, use the local server.

## Categories

### Hero Backgrounds
- `001-aurora-gradient-hero.html`: Aurora Gradient Hero (SaaS landing page hero, behind the headline and call-to-action)
- `002-particle-constellation-hero.html`: Particle Constellation (Developer-tools landing page hero, behind a centered headline, install command and buttons)
- `003-wireframe-terrain-hero.html`: Wireframe Terrain (AI / robotics startup hero, terrain flying toward the viewer below a left-aligned headline)
- `004-chrome-blob-hero.html`: Liquid Chrome Blob (Creative agency hero, a glossy liquid-metal object beside a left-aligned headline on a light page)
- `005-floating-shapes-hero.html`: Floating Shapes (Friendly consumer app hero on a light background, pastel shapes floating around a centered headline)
- `006-fluted-glass-hero.html`: Fluted Glass (Interior / architecture studio hero, a reeded glass panel over a sunlit 3D still life, headline on the glass)
- `007-black-hole-hero.html`: Event Horizon (Deep-tech / space mission launch hero, a cinematic black hole behind a bottom-left headline)
- `008-silk-ribbons-hero.html`: Silk Ribbons (Fashion / beauty brand hero, satin ribbons flowing across the top of an editorial layout)
- `009-ink-wash-hero.html`: Ink Wash Mountains (Tea house / travel brand hero, an ink-wash landscape painted on rice paper behind the headline and booking bar)
- `010-light-doorway-hero.html`: Doorway of Light (Film / game studio trailer hero, a lit doorway at the end of a dark corridor behind the title and trailer buttons)

### Section Backgrounds
- `011-wave-divider.html`: Wave Divider (Animated transition band between a dark stats section and a light pricing section on a SaaS marketing page)
- `012-bokeh-testimonials.html`: Bokeh Lights (Testimonials section of an event-venue software site, glowing behind glass quote cards)
- `013-gradient-fog-features.html`: Gradient Fog (Light-theme features grid of a note-taking app, a slow pastel fog drifting behind the feature cards)
- `014-floating-icons-integrations.html`: Floating Icons (Integrations section of a workflow-automation SaaS, app-style tiles drifting in depth around the search box)
- `015-topo-lines-section.html`: Topographic Lines (Outdoor gear brand "built for the trail" section, animated contour map behind a split layout of copy and product specs)
- `016-rain-glass-section.html`: Rain on Glass (Newsletter signup section of a café and coffee blog, rain sliding down a warm, blurred window)
- `017-caustics-pool-section.html`: Pool Caustics (Booking section of a spa and swim club, light dancing on a pool floor behind the session picker)
- `018-voronoi-cells-section.html`: Living Cells ("Our science" section of a biotech company, a living tissue of cells behind the research pillars)
- `019-halftone-section.html`: Halftone Field (Services section of a risograph print studio, a halftone dot field that swells around the cursor)
- `020-confetti-launch-section.html`: Launch Confetti ("We just launched" announcement section of a team scheduling app, confetti tumbling behind the launch copy)

### Product Showcase
- `021-watch-turntable.html`: Watch Turntable (Smartwatch product page, the hero product block with band color swatches and add-to-bag)
- `022-phone-mockup-tilt.html`: Phone Mockup (Mobile app landing page, the hero block that shows the real app screens beside the download CTA)
- `023-bottle-configurator.html`: Bottle Configurator (Skincare shop product page, the configurable product image next to price, options and add-to-cart)
- `024-headphones-exploded.html`: Exploded View (Headphones product page, the "what's inside" spec section with an exploded view and numbered callouts)
- `025-chair-hotspots.html`: Hotspot Tour (Furniture product page, the main product view with clickable detail hotspots next to price and options)
- `026-etched-product.html`: Engraving Render (Heritage brand product page, the product plate beside the story, finish options and basket button)
- `027-sofa-swatches.html`: Fabric Swatches (Furniture configurator, the room preview above fabric swatches, size options and the order button)
- `028-coffee-steam.html`: Coffee Steam (Coffee roaster shop, the featured-coffee product block with bag options, price and basket button)
- `029-assembly-steps.html`: Assembly Guide (Furniture brand support page, an interactive step-by-step assembly guide next to the parts list)
- `030-ring-sparkle.html`: Ring Sparkle (Jewelry shop product page, the hero product view between the title and the metal, carat and size options)

### Text Effects
- `031-particle-text-assemble.html`: Particle Headline (Product launch hero, the product name rendered as a particle headline above the pitch and pre-order button)
- `032-kinetic-ribbon-text.html`: Kinetic Type Ribbon (Creative agency hero, a full-bleed band of twisting type ribbons between the headline and the intro copy)
- `033-liquid-distortion-title.html`: Liquid Title (Designer portfolio hero, the name set as a large serif title that ripples like water under the cursor)
- `034-text-cylinder-marquee.html`: Rotating Type Ring (Agency services section, the service names wrapped around a slowly rotating 3D cylinder next to the service descriptions)
- `035-glitch-title.html`: Glitch Title (Esports tournament page, the event name as a glitching title above the match schedule)
- `036-letter-blocks.html`: Letter Blocks (Kids' learning app hero, the headline spelled out with chunky toy letter blocks that drop in, hop and flip)
- `037-dissolve-reveal-text.html`: Burn Reveal (Film premiere teaser page, the title burning into view through a noise dissolve with glowing embers at the edge)
- `038-marquee-tunnel-text.html`: Type Tunnel (Design and technology conference hero, an endless tunnel lined with the conference themes behind the event details)
- `039-pixel-text-repel.html`: Pixel Type (Developer conference hero, the event name built from instanced cubes that the cursor pushes away)
- `040-neon-sign-text.html`: Neon Sign (Cocktail bar website hero, the bar's name as a flickering neon sign mounted on a brick wall beside the opening hours)

### Scroll Animations
- `041-scroll-camera-path.html`: Scroll Flythrough (Product story page, a sticky full-screen scene the camera flies through while chapter cards scroll past)
- `042-scroll-shatter.html`: Scroll Shatter ("Break the old way" product story, a sticky scene that shatters and rebuilds while the story scrolls)
- `043-scroll-morph-shape.html`: Scroll Morph (Three-step feature story, a sticky 3D shape beside the copy that morphs into a new form for each step)
- `044-blueprint-build-scroll.html`: Blueprint to Building (Architecture firm case study, a sticky scene where a tower draws itself as a blueprint, then is built and lit as the story scrolls)
- `045-scroll-helix-timeline.html`: Helix Timeline (Company history / "our story" page, a sticky 3D helix of milestones the camera climbs while the history scrolls)
- `046-scroll-day-night.html`: Day to Night (Hotel / resort "a day with us" story, a fixed full-screen scene whose sky and light move from sunrise to night as the story scrolls)
- `047-scroll-card-stack.html`: Card Stack (Pricing / plans page, a sticky deck of 3D plan cards that fans out, lines up for comparison and restacks as the page scrolls)
- `048-scroll-particle-logo.html`: Particles to Logo (Brand reveal / new identity launch page, a sticky particle cloud that assembles into the new logo as the story scrolls)
- `049-popup-book-scroll.html`: Pop-up Book (Children's publisher product story, a sticky desk scene where a hardcover pop-up book opens, pops up, turns a page and pops up again as the page scrolls)
- `050-scroll-planet-zoom.html`: Orbit to Surface (Space startup mission story, a sticky scene that zooms from orbit through the atmosphere to a landing pad as the page scrolls)

### Cursor Interactions
- `051-cursor-ribbon-trail.html`: Ribbon Trail (Creative studio portfolio hero, glowing ribbons that trail the visitor's pointer behind the intro and the selected work list)
- `052-cursor-metaballs.html`: Gooey Cursor (Playful kids' brand landing page, a gooey product stage next to the headline where the pointer becomes a blob)
- `053-ink-trail.html`: Ink Trail (Art gallery exhibition page, live ink on paper behind the exhibition title, dates and visit buttons)
- `054-spotlight-reveal.html`: Spotlight Reveal (Teaser page for an escape room or mystery launch, a pitch-dark scene that the visitor searches with a flashlight)
- `055-repel-particles.html`: Repel Field (Design studio homepage hero, a sunflower disc of particles beside the headline that parts around the pointer and springs back)
- `056-iris-watch.html`: Iris (Optics or biotech product hero, a close-up procedural eye that tracks the visitor inside thin HUD measurement rings)
- `057-ball-pit.html`: Ball Pit (Kids' party venue homepage hero, a glossy ball pit filling the bottom of the section that visitors can stir)
- `058-paint-splats.html`: Paint Splats (Paint and home decor brand hero, a wall the visitor splats with the brand's colors around a paint-chip card)
- `059-sequin-wall.html`: Sequin Wall (Fashion collection landing block, a reversible sequin wall next to the campaign copy that reveals a hidden word when brushed)
- `060-jelly-logo.html`: Jelly Logo (Candy and snack brand homepage hero, the brand's gummy star mark as a wobbly 3D jelly above the headline)

### Cards & Galleries
- `061-hover-wave-cards.html`: Wave Cards (Blog or portfolio index, a grid of article cards whose cover images ripple on hover)
- `062-carousel-ring.html`: Carousel Ring (Portfolio "selected work" section, a 3D ring of project cards with a caption and prev/next controls)
- `063-infinite-drag-gallery.html`: Infinite Canvas (Photographer portfolio home page, a full-bleed endless wall of frames you drag around, with a lightbox)
- `064-curved-gallery.html`: Curved Gallery (Museum or exhibition page, a virtual walk along a curved gallery wall with wall labels)
- `065-displacement-slider.html`: Displacement Slider (Fashion lookbook hero, a full-height image slider with an editorial caption panel)
- `066-page-flip-book.html`: Flip Book (Catalogue or magazine page, an interactive printed catalogue with a table of contents)
- `067-polaroid-scatter.html`: Polaroid Table (Wedding or event photographer's portfolio, a "recent weddings" section styled as prints scattered on a table)
- `068-cover-flow.html`: Cover Flow (Independent record label "new releases" section, album covers in a cover-flow carousel with a release panel)
- `069-pixel-reveal-gallery.html`: Pixel Reveal (Design studio "selected projects" page, project images resolve from pixel blocks as they scroll into view)
- `070-holo-trading-card.html`: Foil Card (Collectible card shop product page, the featured card shown as a tilting foil card next to the buy box)

### Data & SaaS Visuals
- `071-globe-arcs.html`: Network Globe (Global SaaS or edge-network landing page, beside the headline as proof of worldwide coverage)
- `072-bar-chart-3d.html`: 3D Bar Chart (Analytics product landing page, the hero chart card under the headline)
- `073-network-graph.html`: Integration Graph (Integrations or marketplace page, the hero visual that shows every connector around the product)
- `074-server-racks.html`: Data Center (Cloud hosting or infrastructure landing page, the hero visual beside the headline)
- `075-isometric-city-stats.html`: Isometric Metrics (Urban data or proptech startup landing page, a feature section that shows a metric per city block)
- `076-donut-chart-3d.html`: Donut Chart (Personal finance or budgeting app landing page, an app-preview card that shows monthly spending)
- `077-ribbon-line-chart.html`: Ribbon Chart (Investment platform annual report or performance page, the headline chart of the section)
- `078-hex-map-pings.html`: Hex Map Pings (Logistics or last-mile delivery platform, a full-bleed "live operations" hero behind a copy card)
- `079-pipeline-flow.html`: Data Pipeline (ETL or data-platform landing page, a full-width "how data flows" section under the hero copy)
- `080-security-shield-scan.html`: Shield Scan (Cybersecurity SaaS landing page, the centered hero visual under the headline)

### UI & Micro-interactions
- `081-morph-loader.html`: Morph Loader (Full-page preloader for a studio portfolio that counts to 100%, then hands its shape off to the hero)
- `082-noise-page-transition.html`: Noise Transition (Page-to-page transition for a multi-page studio site, plus the WebGL artwork window on each page)
- `083-toggle-switch-3d.html`: 3D Theme Toggle (Light/dark theme switch on a smart-home app landing page that relights its own 3D scene and recolors the whole page)
- `084-success-burst.html`: Success Burst (Beta waitlist signup card: confirms a successful submit with a 3D checkmark and a particle burst)
- `085-lost-404.html`: Lost in Space 404 (404 error page of a developer platform: floating voxel "404", drifting debris, a search box and ways back)
- `086-heart-like-burst.html`: Like Burst (Like button on a post card in a maker community social app: an extruded 3D heart that pops with a burst of tiny hearts)
- `087-flip-countdown.html`: Flip Countdown (Product launch page countdown to the opening of pre-orders, with a notify-me form)
- `088-liquid-button.html`: Liquid Button (Call-to-action buttons on a sparkling-drink product page, filled with liquid that rises and sloshes)
- `089-reading-progress-ring.html`: Progress Ring (Reading-progress indicator and back-to-top button on a long engineering blog article)
- `090-cookie-consent-crumble.html`: Cookie Crumble (Cookie consent banner on a bakery website: the 3D cookie crumbles when you accept, or loses one bite for essentials only)

### Ambient & Brand
- `091-monogram-logo-spin.html`: Monogram Spin (Luxury brand intro or about page, a metal monogram above the brand statement)
- `092-footer-starfield.html`: Footer Horizon (Site footer for a space or connectivity company, behind the link columns, newsletter form and legal line)
- `093-shoreline-footer.html`: Shoreline Footer (Beach resort or hospitality site footer, the sea and sand behind the newsletter, link columns and legal line)
- `094-fireflies-footer.html`: Fireflies (Camping or outdoor brand site footer, a summer-night meadow behind the newsletter, link columns and legal line)
- `095-windswept-tree.html`: Windswept Tree (Garden or eco brand banner, a painterly tree beside the headline and tree-planting call to action)
- `096-lava-lamp-bg.html`: Lava Lamp (Retro brand landing page, a warm lava-lamp background behind the headline, menu cards and order button)
- `097-snowfall-overlay.html`: Snowfall Overlay (Holiday promotion overlay over a whole online shop page, with an on/off toggle)
- `098-sakura-overlay.html`: Sakura Petals (Japanese restaurant spring promotion, cherry blossom petals drifting over the whole page with an on/off switch)
- `099-ai-orb-mark.html`: AI Orb (AI assistant product page, the assistant's animated mark above a prompt box)
- `100-zen-sand-ripples.html`: Zen Sand (Wellness spa landing page, a raked sand garden beside the booking copy)

All 100 prompts are collected in `PROMPTS.md`.
