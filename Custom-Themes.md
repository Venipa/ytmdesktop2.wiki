# Custom Theme Guide (SCSS)

This guide explains how to use the built-in **Custom CSS** feature to create your own theme.

## Requirements

- YTMDesktop with Custom CSS support
- A `.scss` or `.sass` file

## Open Custom CSS Settings

Go to:

- **Settings**
- **Custom CSS**

Enable:

- **Enable Custom CSS**
- **Update on Changes** (optional, recommended for live updates)

Then select your stylesheet in **SCSS File**.

## Default SCSS File Location

If no custom file is configured, the app creates one automatically at:

- **Windows:** `C:\Users\<your-user>\Documents\ytmdesktop\custom.scss`
- **macOS/Linux:** `<Documents>/ytmdesktop/custom.scss`

## Quick Start Theme Example

Originally a default custom.scss theme is saved into your documents upon your first launch.
Otherwise here is an example, Paste this into your `custom.scss`:

```scss
$playerBarBg: #101216;
$accent: #7dd3fc;
$panelBg: rgba(0, 0, 0, 0.85);

ytmusic-app {
  --ytmusic-player-bar-background: #{$playerBarBg};
  --paper-slider-active-color: #{$accent};
  --paper-slider-knob-color: #{$accent};
}

#player-bar-background.ytmusic-app-layout {
  background-color: $panelBg !important;
  backdrop-filter: blur(10px);
}

ytmusic-player-page.ytmusic-app {
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(20px);
}

ytmusic-player-queue-item {
  border-radius: 8px;
  opacity: 0.85;

  &:hover:not([selected]) {
    background-color: rgba(255, 255, 255, 0.06);
    opacity: 1;
  }
}