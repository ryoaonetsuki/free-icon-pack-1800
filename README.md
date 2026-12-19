# Free Icon Pack — 1,938 SVG Icons

1,938 free SVG icons, exported from the Figma Community **"Free Icon Pack 1800+ icons"** by **Leonid Tsvetkov**:
https://www.figma.com/community/file/886554014393250663/free-icon-pack-1800-icons

The original pack states the icons are free for personal and commercial use. All credit for the icon designs goes to the original author. This repository only hosts the exported SVG files for easy reuse — the icons were not authored by the repository owner.

## What's inside

- `icons/` — 1,938 individual `.svg` files, named by icon (e.g. `Wallet_alt_fill.svg`, `Add_Plus.svg`, `Arrow_left.svg`).
- Styles include fill, outline/light, duotone and bold variants where the original pack provides them (see filename suffixes like `_fill`, `_light`, `_duotone`, `_bold`).
- Covers 43 categories from the original pack, including: Arrow, User & Group, Chat, Folder, File, Time, Chart, Health & Medical, Food & Drinks, Shop & Ecommerce, Media, Weather, Sport, Delivery, Design & Developer, Bookmark, Emoji, Menu, Study, and more.
- A few icons share the same name in the original pack; those duplicates carry a `_2` suffix so no icon is lost.

## Usage

### HTML (img tag)

```html
<img src="https://raw.githubusercontent.com/ryoaonetsuki/free-icon-pack-1800/main/icons/Wallet_alt_fill.svg" alt="Wallet" width="24" height="24">
```

### Inline SVG

Copy the contents of any `.svg` file directly into your HTML/React/Flutter code. Inline SVG lets you recolor with CSS `color` / `fill` where paths use `currentColor`, or edit the `fill` attribute directly.

### React

```jsx
import walletIcon from "./icons/Wallet_alt_fill.svg";

<img src={walletIcon} alt="Wallet" width={24} height={24} />
```

### Flutter

Add the SVGs to your assets and render with `flutter_svg`:

```dart
SvgPicture.asset('assets/icons/Wallet_alt_fill.svg', width: 24, height: 24)
```

### Clone everything

```bash
git clone https://github.com/ryoaonetsuki/free-icon-pack-1800.git
```

Raw file URL pattern:

```
https://raw.githubusercontent.com/ryoaonetsuki/free-icon-pack-1800/main/icons/<IconName>.svg
```

## Credit & license note

- Original author: **Leonid Tsvetkov** — https://www.figma.com/community/file/886554014393250663/free-icon-pack-1800-icons
- The original Figma Community pack is described by its author as a free pack of icons for personal and commercial use.
- These files were exported (SVG) from that free pack via Figma. If you use them, keep this credit and check the original listing for any license updates.
