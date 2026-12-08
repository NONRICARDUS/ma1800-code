# Blink

**Live site:** https://nonricardus.github.io/ma1800-code/2706894_MA1800-Web-Art-Project

## About Blink

Blink is a web artwork about the moment between being awake and asleep. It is built from fragments of night: photographs, sounds, and short lines of text, spread across three senses: Sight, Sound, and Touch.

The viewer starts in bed, falling asleep, through three lines of text. They then choose a way into the dream. Every fragment fades. If the viewer clicks in time, they go deeper. If they hesitate, the fragment disappears and a different path appears. There is no way back to the start, like a dream you can't wake up from.

The project uses HTML and CSS only, with no JavaScript, as set in the brief.

## Blink and the internet

Blink treats the web itself as a dream space. In early net.art, like Olia Lialina's _My Boyfriend Came Back from the War_, the hyperlink was the story: where you clicked decided what you saw. Blink uses links the same way, but when you click matters as much as what you click. Hesitate, and the menu sends you somewhere you didn't choose, like drifting from link to link late at night.

Blink is also about how the web forgets. Pages, links and posts disappear all the time. A Pew Research Center study found that 38% of webpages that existed in 2013 were no longer accessible a decade later, usually leaving a "404 Not Found" error. Blink's fading fragments act this out: anything you don't reach in time is gone, and there is no way back.

Finally, Blink rejects the conventions of commercial websites and social media. There is no home button, no menu bar, no feed and no scroll. Where platforms keep everything and keep pulling you back, Blink lets go, and every viewer misses something.

## Influences

**Olia Lialina, _My Boyfriend Came Back from the War_ (1996).** We looked at this in class. The story breaks apart depending on what the viewer clicks. In Blink, the path depends on when the viewer clicks, and what they fail to click in time is lost.

**Rafaël Rozendaal, _into time .com_ (2010).** Rozendaal's websites are the artwork itself, shaped by the viewer's clicks. This made me think of the browser as the space of the piece, not a frame around it.

**JODI, _wwwwwwwww.jodi.org_ (1996).** JODI's site looks broken and is hard to navigate, treating the browser and code as the artwork itself. This made me think about navigation as part of the meaning. Blink has no home button or menu bar, its pages disappear, and its links send you somewhere you didn't choose, so finding your way (or losing it) is the experience.

**Hypnagogia.** The half-asleep state where real things start to turn strange: car lights moving across a ceiling, a clock getting quieter, the cold side of a pillow. The intro lines come from this.

Blink started as memories of leaving home for the first time, and became about dreams because both only leave you fragments. I wanted viewers to feel things slipping away before they can choose. All the photos are my own night shots, kept dark and soft so the pages feel remembered rather than seen.

## Techniques beyond class

Beyond what we covered in class, I taught myself :target, :has(), @keyframes with animation-delay and fill-mode, animation-play-state, CSS Grid, filter and transform.

## Online Research and Coding Resources

While building Blink, I used online resources and my lecture notes to learn the techniques I needed and to fix problems as they came up.

- **MDN Web Docs – :target:** I used this to understand how a link to an id on the same page could show and hide parts of the page, which is how the intro moves from line to line without JavaScript.
- **MDN Web Docs – :has():** I used this when line 1 stayed on screen after being clicked. It showed me how to hide line 1 once something else on the page was targeted.
- **MDN Web Docs – Using CSS animations:** I used this to learn how @keyframes, animation-delay and animation-fill-mode work, for the pulse, the fades, and the photos disappearing one by one.
- **MDN Web Docs – Centering an element:** I used this to centre the intro lines on the screen with flexbox.
- **W3Schools – CSS Grid:** I used this to build the three-column photo collage on the Sight pages.
- **W3Schools – CSS Transitions:** I used this for the slow colour and blur changes on the Touch pages when the viewer hovers.
- **Lecture slides – Adding Audio and Video:** I followed this to add the sound players with controls and loop, and to avoid relying on autoplay.

## Development and problems solved

- **Text not showing:** a missing `>` on a link made the browser read the text as part of the tag. Found using DevTools.
- **Line 2 not appearing:** the divs were nested inside each other, so hiding line 1 hid everything inside it.
- **Photo grid squashed on Sight pages:** the intro's centring was on `body`, which every page shares. I moved it into an `.intro` class used only on the intro.
- **All menu lines showing at once:** the opacity values in the keyframes were flipped.
- **The shudder never started:** the hover rule was inheriting an 8-second delay. Setting the delay to 0s fixed it.
- **Photo pushed below the grid on sight2:** a stray character of text inside the collage was being treated as its own grid item, taking up a cell and pushing a photo onto a new row. Deleting it fixed the layout.

## Testing

I clicked through every route from the intro, checking each real link, each menu link, and that no page links back to the start. I tested in Live Server and on the live GitHub Pages site, where capital letters in file paths matter.
I found and fixed a layout bug on sight2 during testing, caused by stray text inside the grid.

## Further development

- A Touch page where the photo gets colder as the cursor moves from left to right
- More Sound pages, with sounds I record myself
- Making the decoy photos lead to other pages
- Testing with people who have never seen the piece, without instructions

## Resources used

- MDN Web Docs
- Lecture slides
- W3Schools

**Created by me**

- All photographs (night streets, fog, snow, playground, moon, stars)
- All text: the intro lines, menu lines, and the ending line
- Page layouts, HTML and CSS

**Sourced online**

- Sounds from BBC Sound Effects (sound-effects.bbcrewind.co.uk)

## Sources cited

index.html: no external assets

sight1–sight5: my own photographs

sound1:
Clocks
https://sound-effects.bbcrewind.co.uk/search?q=07070155
Rain on window
https://sound-effects.bbcrewind.co.uk/search?q=07043377
Night traffic
https://sound-effects.bbcrewind.co.uk/search?q=07058146

touch1–touch3: my own photographs

Lialina, O. (1996) _My Boyfriend Came Back from the War_. Available at: http://www.teleportacia.org/war/ (Accessed: 8 December 2026).

Rozendaal, R. (2010) _into time .com_. Available at: https://www.intotime.com (Accessed: 8 December 2026).

JODI (1996) _wwwwwwwww.jodi.org_. Available at: https://wwwwwwwww.jodi.org/ (Accessed: 8 December 2026).

Pew Research Center (2024) _When Online Content Disappears_. Available at: https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/ (Accessed: 8 December 2026).
