IMAGES FOLDER
═════════════

Place your own photos here to replace the Unsplash placeholders.

FILES EXPECTED
──────────────
  profile.jpg   →  Used in the Hero section (circular profile photo)
  about.jpg     →  Used in the About section (workspace / candid photo)

HOW TO REPLACE
──────────────
1. Save your photos to this folder as:
     images/profile.jpg
     images/about.jpg

2. Open index.html and find the two <img> tags.

3. Change the src attribute:

   Hero image (find in #hero section):
   ────────────────────────────────────
   BEFORE:
     src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=500&q=80"

   AFTER:
     src="images/profile.jpg"

   About image (find in #about section):
   ──────────────────────────────────────
   BEFORE:
     src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=600&q=80"

   AFTER:
     src="images/about.jpg"

4. Always update the alt attribute to describe YOUR photo:
     alt="Jane Smith — web developer, smiling portrait"

RECOMMENDED SPECS
──────────────────
  profile.jpg  →  Square or portrait (1:1 or 3:4). Min 400×400px. Under 200KB.
  about.jpg    →  Portrait (4:5). Min 600×750px. Under 300KB.
  Format       →  JPG or WebP for best compression.
  Tool         →  Compress at https://squoosh.app before uploading.

ALT TEXT GUIDELINES
────────────────────
  Good:   alt="Alex Rivera — smiling developer working at desk"
  Bad:    alt="photo"
  Bad:    alt="image"
  Bad:    alt=""   (empty — only okay for decorative images)
