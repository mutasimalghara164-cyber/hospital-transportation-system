# 🎨 Design System & Arabic RTL Guidelines

Hospital Transportation System - Design & Localization Standards

---

## 🌍 Arabic RTL Implementation

### Core Principles

1. **Right-to-Left Layout**
   - All text flows from right to left
   - All UI elements mirror horizontally
   - Navigation from right side
   - Buttons and controls on right side

2. **Language-Specific Characters**
   - Proper Arabic script rendering
   - Correct diacritic marks (Diacritics)
   - Proper text shaping (Harakat)

3. **Number Display**
   - Use Eastern Arabic numerals (٠١٢٣٤٥٦٧٨٩) or Western (0-9)
   - Consistent throughout app
   - Dates in Arabic format

### CSS RTL Implementation

```css
/* Global RTL Direction */
html {
  direction: rtl;
  lang: ar;
}

body {
  direction: rtl;
  text-align: right;
  font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

/* Margin/Padding Flipping */
.container {
  margin-right: 16px; /* Instead of margin-left */
  padding-right: 20px; /* Instead of padding-left */
}

/* Layout Flipping */
.flex-row {
  display: flex;
  flex-direction: row-reverse; /* Right to left */
}

/* Transform Flipping */
.sidebar {
  position: absolute;
  right: 0; /* Instead of left: 0 */
}
```

### Android RTL Implementation

```kotlin
// Set RTL in manifest
android:supportsRtl="true"

// Set layout direction
resources.configuration.layoutDirection = View.LAYOUT_DIRECTION_RTL

// In XML layouts
android:layoutDirection="rtl"

// Compose
CompositionLocalProvider(LocalLayoutDirection provides LayoutDirection.Rtl) {
    // Composables automatically handle RTL
}
```

---

## 🎨 Color Palette

### Primary Colors
```
Primary Blue: #007ABA
Primary Dark: #0056a3
Primary Light: #E7F3FF
Secondary: #17A2B8
```

### Semantic Colors
```
Success: #28A745 (أخضر - نجاح)
Warning: #FFC107 (أصفر - تحذير)
Danger: #DC3545 (أحمر - خطأ)
Info: #17A2B8 (أزرق - معلومات)
Neutral: #6C757D (رمادي)
```

### Status Colors
```
Pending: #FFC107 (في الانتظار)
Active: #28A745 (نشط)
Completed: #007ABA (مكتمل)
Cancelled: #DC3545 (ملغى)
Suspended: #FF9800 (موقوف)
Banned: #721C24 (محظور)
```

### Background Colors
```
Light Mode:
  - Background: #FFFFFF
  - Surface: #F8F9FA
  - Border: #E0E0E0

Dark Mode:
  - Background: #1A1A1A
  - Surface: #2D2D2D
  - Border: #404040
```

---

## 📐 Typography

### Font Families
```
Primary: 'Segoe UI', 'Helvetica Neue', Arial, sans-serif
Arabic Support: 'Segoe UI', 'Arial', 'Simplified Arabic', 'Arabic Typesetting'
Monospace: 'Courier New', 'Source Code Pro'
```

### Font Sizes
```
H1: 32px (2rem) - رئيسي
H2: 28px (1.75rem) - ثانوي
H3: 24px (1.5rem) - ثالثي
H4: 20px (1.25rem)
H5: 16px (1rem)
H6: 14px (0.875rem)

Body: 14px (0.875rem)
Small: 12px (0.75rem)
XSmall: 10px (0.625rem)
```

### Line Heights
```
Headings: 1.2
Body: 1.6
Compact: 1.4
Relaxed: 1.8
```

---

## 🚀 Button Styles

### Primary Button
```
Background: #007ABA
Text: White
Padding: 12px 24px
Border Radius: 8px
Font Size: 14px
Font Weight: 600
```

**Example: تسجيل الدخول (Login)**

### Secondary Button
```
Background: Transparent
Border: 2px solid #007ABA
Text: #007ABA
Padding: 10px 22px
Border Radius: 8px
```

**Example: إلغاء (Cancel)**

### Danger Button
```
Background: #DC3545
Text: White
Padding: 12px 24px
Border Radius: 8px
```

**Example: حذف (Delete)**

### Button States
```
Default: Normal appearance
Hover: 10% darker
Active: 20% darker
Disabled: 50% opacity + cursor: not-allowed
Loading: Spinner animation
```

---

## 📱 Layout Spacing

### Spacing Scale
```
XS: 4px
S: 8px
M: 16px
L: 24px
XL: 32px
2XL: 48px
3XL: 64px
```

### Margins & Padding
```
Container Padding: 16px (mobile), 24px (tablet), 32px (desktop)
Card Padding: 16px
Section Margin: 24px
Element Gap: 8px - 16px
```

---

## 🎯 Form Elements

### Input Field
```
Border: 1px solid #E0E0E0
Padding: 12px 16px
Border Radius: 8px
Font Size: 14px
Line Height: 1.6

Focus State:
  Border: 2px solid #007ABA
  Box Shadow: 0 0 0 3px rgba(0, 122, 186, 0.1)

Error State:
  Border: 2px solid #DC3545
  Background: rgba(220, 53, 69, 0.05)
```

### Labels
```
Font Weight: 600
Font Size: 14px
Color: #333333
Margin Bottom: 8px
Text Align: Right
```

### Placeholders
```
Color: #999999
Font Style: Normal
Text Align: Right
```

---

## 🛠️ Component Examples

### Driver Card

```
┌─────────────────────────────────┐
│  صالح المحلي      [Rating: ⭐5]  │
│                                  │
│  المركبة: 101      الحالة: متاح   │
│  المقاعد: 20 متوفر من 50        │
│                                  │
│  الجدول:                         │
│  07:00 - ذهاب                   │
│  12:30 - إياب                   │
│  07:00 - ذهاب                   │
│  08:10 - إياب                   │
│                                  │
│  [حجز الآن]                      │
└─────────────────────────────────┘
```

### Reservation Card

```
┌──────────────────────────────────────┐
│  حجزك برقم #RES123                   │
│                                       │
│  السائق: صالح المحلي                  │
│  المركبة: 101                        │
│  الرحلة: الصباحية (07:00 - 08:30)     │
│  موقع الالتقاط: شارع الأربعين       │
│                                       │
│  الحالة: [في الانتظار] ⏳             │
│                                       │
│  [إلغاء الحجز]  [عرض التفاصيل]      │
└──────────────────────────────────────┘
```

### Notification

```
┌────────────────────────────────────┐
│  ✅ تم قبول حجزك                    │
│                                     │
│  السائق صالح المحلي قبل حجزك      │
│  للرحلة الصباحية. يرجى الاستعداد  │
│  الساعة 07:00 صباحاً               │
│                                     │
│  [تم الفهم]                         │
└────────────────────────────────────┘
```

---

## 🌙 Dark Mode

### Implementation
```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #1a1a1a;
    --bg-secondary: #2d2d2d;
    --text-primary: #ffffff;
    --text-secondary: #b0b0b0;
    --border-color: #404040;
  }
}
```

### Android Dark Mode
```kotlin
// In styles.xml (night)
<style name="AppTheme.Night">
    <item name="colorPrimary">@color/dark_primary</item>
    <item name="colorBackground">@color/dark_background</item>
</style>
```

---

## ♿ Accessibility

### Text Contrast
```
Minimum Ratio: 4.5:1 (Normal text)
Minimum Ratio: 3:1 (Large text)
```

### Touch Targets
```
Minimum Size: 48x48px (Mobile)
Minimum Size: 44x44px (Web)
Spacing: 8px minimum between targets
```

### Screen Reader Support
```
Button labels must be clear
Icons must have aria-labels
Form fields must have labels
Error messages must be associated
```

### Arabic-Specific Accessibility
```
- RTL layout properly announced
- Arabic text properly read
- Numbers pronounced correctly
- Date formats recognized
```

---

## 📱 Responsive Breakpoints

```
Mobile: 320px - 767px
Tablet: 768px - 1023px
Desktop: 1024px+

Stack vertically on mobile
Grid layout on tablet (2-3 columns)
Full layout on desktop (3+ columns)
```

---

## 🎬 Animations

### Transitions
```
Default: 200ms ease-in-out
Micro: 100ms ease-out
Macro: 300ms ease-out
```

### Loading State
```
Spinner animation: Linear rotation
Duration: 1s per rotation
Colors: Primary blue gradient
```

### Navigation
```
Slide animation: 300ms ease-out
From right side (RTL)
Y-position or X-position
```

---

## 📸 Icons

### Icon Standards
```
Sizes: 16px, 24px, 32px, 48px
Format: SVG (Scalable)
Strokes: 2px
Colors: Match text color or semantic color
```

### Icon Direction
```
RTL-Aware Icons:
- Arrows point right (→) for next
- Arrows point left (←) for back
- Some icons don't need mirroring
- Custom Arabic icons when needed
```

### Common Icons
```
← Back / Previous
→ Forward / Next  
✓ Confirm / Accept
✕ Cancel / Close
⌘ Menu
🔔 Notifications
⚙ Settings
```

---

## 🎯 Navigation Patterns

### Bottom Tab Navigation (Mobile)
```
[الحساب]  [الإشعارات]  [الحجوزات]  [السائقون]  [الرئيسية]
```

### Side Navigation (Web/Tablet)
```
═══════════════════════════════════
║                                  ║
║  [الرئيسية]                       ║
║  [السائقون]                       ║
║  [الحجوزات]                       ║
║  [الإشعارات]                      ║
║  [الإعدادات]                      ║
║                                  ║
║  [تسجيل الخروج]                   ║
║                                  ║
═══════════════════════════════════
```

---

## 📊 Form Validation

### Error Display
```
Input field border: Red (#DC3545)
Error message: Positioned below field
Message color: Red
Icon: ⚠ Warning icon
```

### Success Display
```
Input field border: Green (#28A745)
Success message: Positioned below field
Message color: Green
Icon: ✓ Check icon
```

---

## 🎨 Design Tools

Recommended Tools:
- Figma (Collaborative Design)
- Adobe XD
- Sketch
- Protopie (Prototyping)

Design System Files:
- Color palettes
- Component library
- Typography guidelines
- Icon sets
- RTL specifications

---

**Last Updated:** May 31, 2026
**Language:** Arabic (العربية) with English reference
