# OBS Studio Transparent Family Feud Overlay & DMCA-Free Soundboard Guide (2027)

How to host a live Family Feud-style game show on **OBS Studio, Twitch, YouTube Live, TikTok Live, or YouTube Shorts** without writing custom HTML/CSS overlays or risking Content-ID / DMCA audio takedowns.

Full interactive web guide: https://feudmaker.com/guides/obs-family-feud-overlay-soundboard

---

## 1. Three Native OBS Browser Source Layouts

Create a live room at [FeudMaker](https://feudmaker.com/), copy your Stage URL from the private Host Console, and add a **Browser Source** in OBS Studio using one of the three URL parameter presets below:

| Stream Format | Stage URL Query Preset | OBS Canvas Size | Best For |
| :--- | :--- | :---: | :--- |
| **Alpha-Transparent Overlay** | `/stage/CODE?mode=obs&bg=transparent&hud=clean` | `1920 × 1080` | Layering the glowing flip-board cleanly over live webcams, VTuber avatars, or custom scene artwork with zero green-screen spill |
| **Chroma-Green Keying** | `/stage/CODE?mode=obs&bg=chroma-green&hud=clean` | `1920 × 1080` | Hardware switchers (ATEM Mini), vMix, or pipelines that prefer classic `#00FF00` chroma key |
| **9:16 Vertical Shorts / TikTok** | `/stage/CODE?ratio=9x16&hud=clean` | `1080 × 1920` | YouTube Shorts Live, TikTok Live, and Instagram Reels with split-screen contestant cams |

### Recommended OBS Browser Source Properties
- **Control audio via OBS:** Checked (lets you balance game-show SFX cleanly on its own mixer track without doubling desktop audio).
- **Custom CSS:** Leave empty for alpha-transparent mode—the page already renders a transparent background.
- **Shutdown source when not visible:** Unchecked during a live show so the WebSocket stays connected between scenes.

---

## 2. Keeping Answers Hidden & Blocking Stream-Sniping Raids

1. **Separate Host & Audience Screens:** Keep your Host Control Console (`/host/CODE#secret=...`) on a second monitor—or scan the **Handheld Phone Remote QR** inside the Host Console so you can flip tiles and trigger strikes from your phone while OBS only captures the clean `/stage/CODE` Browser Source.
2. **Toggle Stream-Safe Mode:** Hides the 6-character room code and join QR code from the public Stage overlay and activates nickname profanity filtering.
3. **Lock Lobby Before Going Live:** Invite your Discord or panel contestants first, then click **Lock Lobby** so viewers cannot join mid-broadcast.

---

## 3. 100% DMCA & YouTube Content-ID Safe Soundboard

Using ripped TV show audio clips triggers automated YouTube Content-ID claims and Twitch VOD mutes. FeudMaker synthesizes all **6 broadcast sound effects** directly in the browser via the Web Audio API (zero copyrighted samples):

1. **Answer Flip Ding** — bright chime on revealed survey tiles
2. **Big Strike X Buzz** — classic low game-show buzzer for wrong guesses
3. **Face-Off Buzz-In** — crisp contestant lock-in tone
4. **Fast Money Timer Tick** — rhythmic 20s / 25s countdown cue
5. **Duplicate Answer "Eh-Eh!"** — instant double-horn cue during Fast Money Player 2
6. **Round Win Fanfare** — celebratory chord on board clear or steal

You can test all 6 sound effects directly with zero sign-up on the **[Free Online Buzzer & Soundboard](https://feudmaker.com/online-buzzer)**.

---

## 4. Preventing Echo on Zoom / Microsoft Teams / Discord

- Use **Stage-Only Audio Routing** in the Host Console when sharing the Stage browser tab (or routing via OBS Virtual Camera + OBS audio monitor).
- Mute the Host Console's own SFX output so your open microphone never loops the buzzer ding back into the call.
- Before going live, poll your Discord community or YouTube subscribers with a zero-login blind poll at https://feudmaker.com/surveys so the live answers actually come from your own audience.
