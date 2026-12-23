# Brag Plan: Magpie

## What is this app?
Magpie is a free, open-source Windows app: select text in any app, click "Ask Magpie", and a small floating window explains it over the page you are reading, so you never leave it.

## The angle
Controlled distraction. Looking something up is easy; staying in the page afterwards is not. The video shows a real rabbit hole (three levels deep) opened and closed while the page behind never moves. The page is the star: it is the one thing that does not change.

## Hook (first 2-3 seconds)
"Mid-read." then "A term you don't know." over a dimmed article page.

## Key moments (the middle)
- Drag-select "Leaky Integrate-and-Fire (LIF)", the blue Ask Magpie button pops up beside it, cursor clicks it.
- The popup opens with the selection attached, "what is this?" is typed, Return, and the real answer appears with blue terms.
- Cursor clicks the blue term "membrane potential": a second window opens on top. Then "action potential": a third.
- Esc: the popups close one by one, and the selection is still highlighted on the untouched page.

## Outro / punchline
Esc, back to the page. End card: "Magpie. Ask anything. Stay in the page."

## User flow worth showing
Entry: highlight text. Key action: click Ask Magpie, read the answer, click a blue term to dig deeper. Result: Esc, back on the same page.

## Tone
- Preset: polished
- Creative direction: quiet premium product film
- Interpretation: few scenes, long holds, restrained sound, the real UI doing the talking. No jokes, no hype words.

## Format: landscape — 1920x1080
## Duration: 21 seconds

## Visual identity (from the project: src/ui/theme.css, dark mode)
- Background: #1c1c1e page, popup glass rgba(30,30,33,.58)
- Accent: #0a84ff (soft: rgba(10,132,255,.18))
- Text: rgba(255,255,255,.92), secondary rgba(235,235,245,.62)
- Display font: Segoe UI Variable Display (system stack: SF Pro Display, Segoe UI)
- Body font: Segoe UI Variable Text
- Strongest visual element: the popup itself, the blue .dig terms, the Ask Magpie pill

## Share copy (draft)
Magpie: select text anywhere, click Ask Magpie, and the answer opens over your page. Go three terms deep, press Esc, and you are back exactly where you were.

## Audio direction
- Role: sparse professional accents over a warm bed
- Music: happy-beats-business-moves-vol-11 (114.84 BPM), quiet bed, fade out over the end card
- Music treatment: starts at 0, volume ~0.35, fade-in 0.6s, fade-out 2.5s
- Music cue guidance: bundled preset read. Strong cues used: 3.70s (Ask Magpie button appears), 6.34s (answer starts), 9.50s (first term click), 12.65s (second term click), 17.91s (end card). Beat grid used only for the sequential answer lines.
- Audio-reactive treatment: none (the extraction helper ships with a Hyperframes skill that is not installed here; skipped, not blocking)
- SFX posture: sparse, motion-matched: soft clicks on the three clicks, a quiet drop when each popup opens, a click on Esc
- Audio-coupled moments: button click, term clicks, Esc
- Restraint rule: no whooshes, no stingers, nothing louder than the music bed

## Storyboard

### Scene 1 — Hook — 2.4s
Dimmed article page, text "Mid-read." then "A term you don't know." Each held at least 1.2s settled.
Sequential/interaction: none
Audio intent: music bed fades in, nothing else
Transition mood: soft → Scene 2

### Scene 2 — Select and ask — 2.5s (2.4 to 4.9)
Cursor drags across "Leaky Integrate-and-Fire (LIF)", highlight grows with it. The Ask Magpie pill appears at 3.70s, cursor clicks it at 4.7s.
Sequential/interaction: yes — simulated drag selection and click
Audio intent: one soft click
Transition mood: clean → Scene 3

### Scene 3 — The answer — 4.1s (4.9 to 9.0)
Popup opens over the page with the selected-text chip. "what is this?" types, Return, the real LIF answer fills in line by line (reveal fast, then hold the whole answer ~1.5s).
Sequential/interaction: yes — typing, then lines arrive one by one (answer reveal starts on the 6.34s cue)
Audio intent: a quiet drop when the popup opens
Transition mood: clean → Scene 4

### Scene 4 — Dig deeper — 7s (9.0 to 16.0)
Cursor clicks the blue term "membrane potential" (9.50s): a second popup opens on top with the real answer. Cursor clicks "action potential" (12.65s): a third. Caption: "Click a blue term to dig deeper." (the app's own words).
Sequential/interaction: yes — two simulated clicks, two stacked windows
Audio intent: soft click plus drop per level
Transition mood: clean → Scene 5

### Scene 5 — Back to the page — 1.9s (16.0 to 17.9)
Esc key chip appears. Popups close top to bottom. The page and the highlighted phrase are exactly where they were. Caption: "Esc. Back to your page."
Sequential/interaction: yes — three popups close one by one
Audio intent: one click on Esc, then quiet
Transition mood: soft → Scene 6

### Scene 6 — End card — 3.1s (17.9 to 21)
"Magpie", "Ask anything. Stay in the page.", "Free and open source. Windows 10 and 11.", "github.com/rudranshnareda/Magpie".
Sequential/interaction: none
Audio intent: music resolves and fades out
Transition mood: soft

**Music mood for this video:** warm, light, business-friendly
**Audio summary:** a quiet beat underneath, three soft clicks and a few small drops that match what the cursor does, then the music fades out under the end card.

## Notes
- The article page is a recreation with generic chrome (no site branding). The phrase "Implements the Leaky Integrate-and-Fire (LIF) neuron model..." is taken from the spec text you were reading.
- All three popup answers are the real answers Magpie returned in your screenshots (Groq, openai/gpt-oss-120b), lightly trimmed to fit.
- Music credit required (CC BY 4.0): "Music: Sascha Ende, ende.app (CC BY 4.0)". It is in share-copy.txt.
