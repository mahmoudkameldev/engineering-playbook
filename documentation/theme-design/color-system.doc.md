#  Color System

> This document serves as the "Source of Truth" for the brand's color system. When generating UI, code, or design suggestions, you MUST adhere to the definitions, constraints, and logic defined below.

## 1. System Overview

- **Brand Name:** [Insert Brand Name]
- **Design Philosophy:** [e.g., Modern, Professional, Minimalist, Energetic]
- **Primary Goal:** [e.g., High readability, accessibility, and trust]

---

## 2. Color Palette Definitions (The Schema)


| Category      | Token Name        | Hex Code  | Usage Intent        | AI Logic/Rules                                     |
| ------------- | ----------------- | --------- | ------------------- | -------------------------------------------------- |
| **Primary**   | `color-primary`   | `#000000` | Main brand identity | Use for primary buttons, active states, and logos. |
| **Secondary** | `color-secondary` | `#FFFFFF` | Supporting identity | Use for secondary actions and background accents.  |
| **Accent**    | `color-accent`    | `#FF5733` | Attention grabber   | Use sparingly (<10%) for CTAs or highlights.       |
| **Neutral**   | `color-bg-main`   | `#F8F9FA` | Page background     | Default background for all main layouts.           |
| **Neutral**   | `color-text-main` | `#212529` | Primary text        | Default color for body text and headings.          |


---

## 3. Semantic Colors (Functional Logic)

AI should use these colors based on the *meaning* of the UI element:

- **Success:** `#28A745` (Use for: Completed tasks, positive notifications, save buttons).
- **Error:** `#DC3545` (Use for: Validation errors, destructive actions like "Delete").
- **Warning:** `#FFC107` (Use for: Cautions, pending states).
- **Info:** `#17A2B8` (Use for: Neutral tips, help icons).

---



## 4. AI Application Rules (The "How-To")



### A. The 60-30-10 Rule

When generating layouts, maintain this distribution:

1. **60% Neutral/Background:** Use `color-bg-main`.
2. **30% Primary/Secondary:** Use `color-primary` or `color-secondary`.
3. **10% Accent:** Use `color-accent` for the most important action on the screen.



### B. Accessibility & Contrast (WCAG)

- **Constraint:** AI must ensure a contrast ratio of at least **4.5:1** for normal text and **3:1** for large text.
- **Rule:** Never use `color-primary` text on a dark background without checking contrast.



### C. Dark Mode Logic

If `theme == 'dark'`:

- Swap `color-bg-main` with `#121212`.
- Swap `color-text-main` with `#E0E0E0`.
- Desaturate `color-primary` by 20% to avoid eye strain.

---



## 5. Technical Implementation (For Developers)



### CSS Variables

```css
:root {
  --brand-primary: #000000;
  --brand-secondary: #ffffff;
  --brand-accent: #ff5733;
  --success: #28a745;
  --error: #dc3545;
}
```



### Tailwind Config Snippet

```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          primary: "var(--brand-primary)",
          accent: "var(--brand-accent)",
        },
      },
    },
  },
};
```

---



## 6. Usage Examples for AI

- **Scenario:** User wants a "Contact Us" button.
- **AI Decision:** Apply `color-primary` with `color-secondary` text. Add a hover state using a 10% darker shade of `color-primary`.
- **Scenario:** User wants a "Delete Account" modal.
- **AI Decision:** Use `color-error` for the confirm button and `color-text-main` for the warning description.

