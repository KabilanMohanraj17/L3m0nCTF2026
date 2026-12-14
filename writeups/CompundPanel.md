# CompoundPanel — Writeup

**Level/Domain:** Low / OSINT  
**Primitive:** P-PERCEPT (compounding perceptual read + contextual OSINT leap + anti-automation interlock)

## Challenge

A "leaked" photo of an analog departure board / gauge cluster is served on a cryptic terminal-themed site. **Six panel feeds** (Feeds A–F) are displayed — one is authentic, the other five are decoys. The feeds are dynamically shuffled, and the live row indicator (`>>`) can appear on any row of the board. The gauge has **no digit labels** (only 10 tick marks), and the station sign provides a **real-world address/cross-street** requiring an OSINT lookup. Everything needed is in the pixels — there is **no useful EXIF or metadata**.

A built-in **interactive decryption interface** with a physical **interlock switch** lets players submit extracted findings and receive the dynamic flag if correct.

## Solve Path

1. **Visit the site.** Browse to `http://HOST:8080/` (or `http://localhost:8000/` in local mode). A CRT-terminal-styled page loads with a live transmission header, optical trace sensor switch, and six panel feeds (Feeds A–F).

2. **Locate the authentic live feed.** Inspect the 6 panel cards. Find the unique panel displaying the green **`>>` indicator** on its departure board. The live panel can be any feed from A through F.

3. **Read the departure board digits.** Check which row is flagged with the `>>` marker (**Top [Row 0], Middle [Row 1], or Bottom [Row 2]**). Read the 8 flip-digits from left to right along that active row.

4. **Read the gauge.** An analog circular gauge has a red needle pointing to one of 10 tick mark positions (0 through 9 from left to right). Count the tick marks to quantise the needle position to a single digit.

5. **OSINT the station address.** Read the green sign on the live feed, which shows an iconic transit address/cross-street:
   - `89 E 42ND ST` → Grand Central Terminal → Code: `GRA`
   - `7TH AVE & W 32ND ST` → Penn Station → Code: `PEN`
   - `50 MASSACHUSETTS AVE` → Union Station → Code: `UNI`
   - `EUSTON RD N1 9AL` → King's Cross Station → Code: `KIN`
   - `18 RUE DE DUNKERQUE` → Gare du Nord → Code: `GAR`
   
   Take the first 3 uppercase letters of the station name (e.g. `PEN`, `GRA`, `UNI`, `KIN`, `GAR`).

6. **Disengage the Optical Trace Interlock Switch.** At the top of the interface, toggle the **OPTICAL TRACE SENSOR / INTERLOCK** switch to **OFF (DISENGAGED)**.

7. **Submit via validation form.** Enter the three findings into the form and click **VALIDATE**. If correct and the interlock switch is OFF, the flag is granted:
   `L3m0n{eeb25137b39a774fbc86bff6d1a743ee}` (default / operator configured).

## Hardening & Anti-AI Features

- **Dynamic Feed Shuffling:** The authentic target panel is randomly assigned to Feed A through F at instance creation.
- **Randomized Active Row:** The `>>` indicator randomly flags Row 0, 1, or 2.
- **OSINT Address Pivot:** Pure OCR cannot guess the station code; an OSINT lookup of the street address is necessary.
- **Interlock Switch Gate:** Protects against blind automated curl/POST scripts unless the interlock state protocol is observed.
- **Visual Degradation:** Gaussian blur, noise, diagonal glare, and vignette cause compounding per-read perceptual errors for multimodal models.
- **No Metadata Leak:** EXIF/XMP stripped on render.
