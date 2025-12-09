# Customization Guide

This page explains how to modify the template to match your company branding.

---

## 🎨 Colors
Edit gradients in `id_card_styles.css`:
background: linear-gradient(135deg, #0052cc, #003380);



Change to your corporate colors.

---

## 🖼 Logo & Watermark
Replace:
/files/fgyhggggggg.svg

With your own file:
- Upload to ERPNext File Manager
- Update the file path

---

## 📏 Card Dimensions
Current size:
width: 9.2cm;
height: 5.7cm;

Adjust for:
- PVC printer size
- Custom badge layouts

---

## 🔲 QR Code Customization
Static URL:
?data=https://greenhouseintdev.com/

Dynamic QR:
?data={{ doc.name }}

Or:
?data=https://yourdomain.com/employee/{{
 doc.name }}


---

## 🌐 Language Customization
Modify labels:
姓名 Name:
工号 ID:


---

## ✍ Signature Field
Adjust signature line width:
width: 70%;


---

More advanced customizations coming soon.





