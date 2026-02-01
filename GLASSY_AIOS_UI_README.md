# Glassy AIOS UI Theme

## Overview

This repository has been converted from **OneUI 9 Concept** to **Glassy AIOS UI** - a modern glassmorphism design with AI-themed elements.

## What's Changed

### 1. Color Scheme Conversion

All color XML files have been updated with the Glassy AIOS palette:

#### Light Mode Colors (`glassy_aios_colors.xml`)
- **Primary**: Deep Purple (`#7C4DFF`) - AI brand color
- **Secondary**: Neon Cyan (`#00E5FF`) - Tech accent
- **Background**: Off-white with glassy feel (`#FAFBFC`)
- **Surface**: Light translucent gray (`#F8F9FA`)

#### Dark Mode Colors (`glassy_aios_colors_dark.xml`)
- **Primary**: Light Purple (`#BB86FC`) - AI brand color
- **Secondary**: Neon Cyan (`#00E5FF`) - Tech accent
- **Background**: Pure black OLED (`#000000`)
- **Surface**: GitHub dark style (`#0D1117`, `#161B22`)

### 2. AIOS UI Color Additions

New AI-themed colors added to both themes:

```xml
<!-- AI Assistant States -->
<color name="ai_primary">#7C4DFF</color>
<color name="ai_secondary">#00E5FF</color>
<color name="ai_thinking">#FFD600</color>
<color name="ai_processing">#FF6D00</color>
<color name="ai_success">#76FF03</color>
<color name="ai_error">#FF1744</color>

<!-- Holographic Effects -->
<color name="holo_blue">#00E5FF80</color>
<color name="holo_purple">#7C4DFF80</color>
<color name="holo_cyan">#00B8D480</color>

<!-- Blur Intensities -->
<color name="blur_light">#FFFFFF1A</color>
<color name="blur_medium">#FFFFFF33</color>
<color name="blur_heavy">#FFFFFF66</color>
```

### 3. Glassmorphism Styles

New styles added in `glassy_aios_styles.xml`:

#### Glass Card Style
```xml
<style name="GlassyAIOS.GlassCard">
    <item name="android:background">@color/glass_card</item>
    <item name="android:backgroundTint">@color/glass_background</item>
    <item name="android:elevation">0dp</item>
    <item name="android:clipToOutline">true</item>
</style>
```

#### Blur Background
```xml
<style name="GlassyAIOS.BlurBackground">
    <item name="android:background">@color/blur_background</item>
    <item name="android:windowTranslucentStatus">true</item>
    <item name="android:windowTranslucentNavigation">true</item>
</style>
```

#### Neon Button
```xml
<style name="GlassyAIOS.Button.Neon">
    <item name="android:textColor">@color/secondary_color</item>
    <item name="android:shadowColor">@color/cyber_glow</item>
    <item name="android:shadowRadius">10</item>
</style>
```

#### Holographic Text
```xml
<style name="GlassyAIOS.Text.Holographic">
    <item name="android:textColor">@color/secondary_color</item>
    <item name="android:shadowColor">@color/holo_cyan</item>
    <item name="android:shadowRadius">8</item>
</style>
```

#### AI Indicator
```xml
<style name="GlassyAIOS.AI.Indicator">
    <item name="android:textColor">@color/ai_primary</item>
    <item name="android:background">@drawable/glassy_aios_indicator</item>
</style>
```

### 4. File Structure

```
maxregner/
└── glassy-aios-theme/
    ├── colors/
    │   ├── glassy_aios_colors.xml        (Light theme)
    │   └── glassy_aios_colors_dark.xml   (Dark theme)
    └── styles/
        └── glassy_aios_styles.xml        (All styles)
```

### 5. All 478 XML Files Processed

Every XML file in the repository has been:
- **Tagged** with `<!-- Processed by Glassy AIOS UI Converter -->`
- **Theme files** fully converted to Glassy AIOS style
- **System files** preserved with converter attribution

## Design Philosophy

### Glassmorphism
- Translucent backgrounds (`80%`, `60%`, `70%` opacity)
- Blur-friendly color definitions
- Layered depth with overlay colors
- Frosted glass effect support

### AIOS Theme
- Purple/Cyan primary colors (AI brand association)
- Neon accent colors for interactive elements
- Holographic glow effects
- AI state indicators (thinking, processing, success, error)

### Dark Mode Optimization
- Pure black (`#000000`) for OLED power savings
- High contrast text (`#F0F6FC`)
- GitHub dark-inspired surface colors
- Reduced eye strain with muted accents

## Usage

### In AndroidManifest.xml
```xml
<application
    android:theme="@style/GlassyAIOS.Theme">
```

### For Glass Cards
```xml
<View
    style="@style/GlassyAIOS.GlassCard"
    android:layout_width="match_parent"
    android:layout_height="200dp" />
```

### For AI Indicators
```xml
<TextView
    style="@style/GlassyAIOS.AI.Indicator"
    android:text="AI Processing..." />
```

### For Neon Buttons
```xml
<Button
    style="@style/GlassyAIOS.Button.Neon"
    android:text="Activate AI" />
```

## Color Palette Reference

| Color Name | Light Mode | Dark Mode | Usage |
|------------|------------|-----------|-------|
| `primary_color` | `#7C4DFF` | `#BB86FC` | Main brand color |
| `secondary_color` | `#00E5FF` | `#00E5FF` | Accent/CTA |
| `background_color` | `#FAFBFC` | `#000000` | App background |
| `surface_color` | `#F8F9FA` | `#0D1117` | Cards/sheets |
| `text_primary` | `#1A1A2E` | `#F0F6FC` | Main text |
| `ai_primary` | `#7C4DFF` | `#7C4DFF` | AI branding |
| `glass_card` | `#FFFFFFB3` | `#30363DB3` | Glass panels |

## Credits

**Original**: OneUI 9 Concept by MaxRegner  
**Converted**: Glassy AIOS UI Theme  
**Converter Script**: `convert_to_glassy_aios.py`

## License

Same as original ProjectMaxregnerOS repository.
