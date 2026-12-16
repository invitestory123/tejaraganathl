# Editing Guide — Teja Tiles & Sanitaryware (Tirupati 3rd Branch)

Customization guide for the **Teja Tiles & Sanitaryware — 3rd Branch Grand Inauguration** invitation.

## Primary Configuration Data

All text, date, countdown, scratch-card details, galleries, venue, BGM, and media paths live in:
- `editable/showroom-data.js`

### What to edit in `editable/showroom-data.js`:
- **Brand & Inauguration Details (`brand`)**: `name`, `subtitle`, `motto`, `branchBadge`, `blessing`, `dateDisplay`, `city`
- **Countdown (`countdown.targetISO`)**: `"2026-12-25T10:00:00+05:30"`
- **Scratch-to-Reveal Card (`scratchCard`)**: `day`, `date`, `monthYear`, `city`
- **Invitation Message (`story`)**: `script`, `title`, `text`
- **Showroom Showcase (`showroomMoment`)**: `script`, `captionTitle`, `captionText`
- **Inauguration Programme (`programme[]`)**: Ribbon Cutting (`10:00 AM`), Inaugural Lunch, and Sreenivasa Kalyana Pooja with the blessings of Lord Balaji
- **Brand Galleries (`galleries[]`)**: Simpolo Gallery, RAK Gallery, GROHE Gallery, and American Standard Gallery
- **Venue (`venue`)**: `title`, `subtitle`, `address`, `mapQuery`
- **Assets (`assets`)**:
  - `editable/assets/teja-opening.mp4` — Opening door-reveal MP4 (default template intro with couple removed)
  - `editable/assets/entrance-first-frame.png` — First frame poster for entrance doors
  - `editable/assets/hero-art.png` — Hero artwork
  - `editable/assets/showroom.jpg` — Teja Tiles & Sanitaryware 3rd branch showroom photo
  - `editable/assets/teja-logo.jpg`, `teja-logo-mark.png`, `teja-logo-gold.png` — Registered TEJA logo
  - `editable/assets/og-teja-showroom.png` — Footer art & social share image
  - `editable/assets/bgm.mp3` — Background music track (1:04 / 64s)

## Testing

```bash
node --check editable/showroom-data.js
node --check assets/index-C-L_hRfU.js
```
