# ♡ Dolly's vanity ♡

A pixel-art makeover game for AO3, made with **HTML and CSS only**, with no scripts at all.
Change Dolly's hair, eyes, make-up, accessories and background, take on client requests, and snap a Polaroid of the finished look.

![Dolly's looks](https://raw.githubusercontent.com/nicolaisromanovz-maker/dolly-vanity-looks/main/1.png)

---

## How it works (no coding knowledge needed!)

**1. Dolly is made of tiny squares.**
She isn't an uploaded picture. She's built from little coloured squares, a bit like cross-stitch. The code lists every square with its position and its colour, about **21,700 squares** in all.

**2. She works like a paper doll.**
Dolly is built in layers stacked on top of each other: the hair at the back, her face, her make-up, the hair at the front, then her accessories. Every option (each hairstyle, each lipstick, each bow) is its own layer, and it stays hidden until you pick it.

**3. The buttons are a trick, because AO3 doesn't allow scripts.**
Each button is really a stack of the little fold-out boxes AO3 uses for spoilers. When you tap one, it opens or closes and the next one appears. After the last one, it loops back to the start. The style sheet keeps an eye on which box is open and shows the matching layer.

**4. The colours are filters, like on Instagram.**
Her hair, her eyes and her nightie are drawn in grey, and a filter tints them. That way one drawing covers all nine hair colours, so nothing has to be drawn nine times.

**5. The client requests are "if this, then that" rules.**
For example: *if the card says Tea party, and the hair is pink, and she's wearing pearls, and her lips are glossy → show the banner and the sparkles.*

**6. The photo is a lighting effect.**
When you tap the button, a white rectangle appears and fades away (the flash). Then the picture gets a white border and tilts slightly, like a Polaroid.

---

## How to build it by hand, step by step

### Step 1: Plan it on paper
Write down everything the reader can change: hairstyle, hair colour, eyes, eyeshadow, lashes, blush, lips, extras, accessories, necklace, nightie and background. Then list the options under each one.
*It's like writing a shopping list before cooking: you know what to draw before you start.*

### Step 2: Draw Dolly in a pixel-art program
Use a free program such as **Piskel** or **Aseprite**. Pick a small canvas (Dolly is 64 × 72 squares). Draw each part **on its own layer**:
- the face and body
- each hairstyle, split into **back hair** (behind the face) and **front hair** (the fringe)
- each make-up option, accessory and necklace

Draw the hair, the eyes and the nightie in **shades of grey only**, because they'll be coloured later. Save every layer as its own picture with a see-through background.
*Think of tracing paper: each sheet holds one thing, and they all line up.*

### Step 3: Turn each drawing into code
Run each picture through an online "image to CSS box-shadow" converter. It gives you back one long line of text that lists every square, like this:

```css
box-shadow: 4px 0 #ffd6e8, 8px 0 #ffd6e8, 12px 0 #c2477a;
```

*Picture one tiny square with a stamp: the code says "stamp a pink copy here, another there…" until the whole drawing appears.*

### Step 4: Set up AO3
On AO3, go to **Skins → Create Work Skin**. Every rule you write there has to start with `#workskin`. AO3 doesn't allow scripts, ids or inline styles, so everything works with **classes** and **CSS** alone. The HTML goes into the chapter box.

### Step 5: Build the stage
Make one box to be the canvas. Put every layer inside it, all stacked in exactly the same spot, and give each one a number that sets which is on top (back hair 1, face 2, make-up 5, front hair 11, accessories 12…).
*Like paper dolls: the dress goes on top of the doll, never underneath.*

### Step 6: Make a button that loops
Each button is a stack of AO3's fold-out spoiler boxes, and only one shows at a time:

```html
<div class="ciclo b-pelo">
  <details class="o1"><summary>hair colour: chestnut</summary></details>
  <details class="o2"><summary>hair colour: honey blonde</summary></details>
  <details class="o3"><summary>hair colour: platinum</summary></details>
</div>
```

A few CSS rules hide every box except the one right after the last one you tapped. When you reach the end, it goes back to the first.
*Like flipping through a ring binder that never runs out of pages.*

### Step 7: Connect each button to its drawing
Write a rule that says *"when this button is on option 3, show layer 3"*. The `:has()` selector lets the page check which box is open.

```css
#workskin .tocador:has(.b-peinado > [open] + .o3:not([open])) .pelo-3 { display: block; }
```

*It's a light switch: the button is the switch, the drawing is the bulb.*

### Step 8: Add the colours with filters
Instead of drawing the hair nine times, tint the grey drawing:

```css
#workskin .tinte-pelo { filter: sepia(1) saturate(3) hue-rotate(-58deg) brightness(1.2); }
```

*Like an Instagram filter on a black-and-white photo.*

### Step 9: Add the background
Add one more looping button. Each option changes the canvas's wallpaper (stripes, flowers or stars, all made with gradients) and the colour of the mirror frame. The mirror is just an oval box with a thick border. The fairy lights are one small dot copied around the oval.

### Step 10: Add the client requests
Make a looping card: option 1 is *Free play*, and the rest are the requests. Then write an "if this, then that" rule for each request:
*If the card says Tea party **and** the hair is candy pink **and** she has pearls **and** glossy lips → show "Request complete!" and the sparkles.*
Each button can be written down in two ways, so every request needs a handful of versions of the same rule. Copy, paste and check.

### Step 11: Add the photo button
Use one ordinary fold-out box (not a looping one):
- **The flash:** a white rectangle that pops up instantly when you open the box, then fades out over about a second.
- **The Polaroid:** while the box is open, the canvas gets a thick white border, tilts slightly and shows a caption underneath. The buttons hide so the picture looks clean for a screenshot.

### Step 12: Add the spoiler guide
Underneath the game, add one more fold-out box with every look listed and a picture of each one. Upload the pictures to **GitHub**, use the "Raw" link, and put it in an `<img>` tag. (Avoid Imgur, because it's blocked for readers in the UK.)

### Step 13: Test everything
- **Preview** the chapter. AO3 adds extra paragraph tags to your HTML, which can push things out of place, so add rules that cancel them.
- Tap **every button all the way round**, at least twice.
- Check it **on a phone** and with **dark site skins**.
- Keep the CSS **under AO3's size limit** (about 500,000 characters).

### Step 14: Post it ♡
Attach the work skin to your fic, paste the HTML into the chapter, and post!

---

## How long would it take by hand?

It depends a lot on who's making it. As a rough guess, for someone who already knows HTML and CSS and works three or four hours a day:

| Part | Rough time |
|---|---|
| Drawing everything in a pixel-art program (the face, 8 hairstyles with front and back pieces, make-up, accessories) | 1–2 weeks |
| Turning the drawings into code with a converter and lining up the layers | 3–5 days |
| Building the looping buttons and the rules for every option and request | 1 week |
| Backgrounds, the Polaroid and the spoiler guide | 2–3 days |
| Testing on AO3, on mobile and with dark skins, and fixing whatever breaks | 3–5 days |

**Total: roughly 4 to 6 weeks.** For someone still learning it could easily take months, because AO3's no-script tricks are barely documented anywhere.

Typing out all 21,700 squares one by one, with no tools at all, isn't realistic. That alone would take weeks, and it would be very easy to make mistakes. Anyone doing pixel art for AO3 uses a converter.

---

## Files

- `workskin.css`: paste into **Skins → Create Work Skin** on AO3
- `chapter.html`: paste into the chapter box (HTML mode)

♡ Thank you for playing!
