# Template Structure

The project consists of two main files:

---

## 1. id_card_template.html
This is the **Jinja + HTML** template used by ERPNext to render the ID card.

### Responsibilities:
- Looping two cards per sheet
- Loading employee photo
- Displaying name, ID, designation, department
- Watermark placement
- Back card section (logo, contact, QR code)

### Key Concept: Two-card loop
{% for i in range(2) %}
This creates:
- Card 1 front
- Card 1 back
- Card 2 front
- Card 2 back

---

## 2. id_card_styles.css
This file controls all visual styling.

### Responsibilities:
- A4 page layout
- Card dimensions
- Flexbox alignment
- Colors, spacing, typography
- Logo watermark opacity
- Print optimizations

---

## Folder Structuresrc/
├── id_card_template.html
├── id_card_styles.css
assets/
└── preview.png

See the [[Customization Guide]] for editing colors, spacing, and branding.





