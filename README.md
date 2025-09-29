# **ULTRA-COMPACT USER CARD SUMMARY**

This document outlines the **structure** and **styling** for your **horizontally-arranged** user profile cards.

---

## **HTML Structure** (The **Crucial Pieces**)

The entire component is built on repeating the **`<div class="user">`** container. Each one holds **four** main elements:

* **`<img class="image">`**: The **primary profile photo**.
* **`<p class="name">`**: The **bold user name**.
* **`<div class="mutual-div">`**: Contains the **small mutual friend icon** and count.
* **`<button class="Add">`**: The **main action button**.

---

## **CSS Styling** (The **Visual Rules**)

| **Class** | **Function** | **Key Styling Property** |
| :--- | :--- | :--- |
| **`.user`** | **Card Layout** | **`display: inline-block;`** to force **horizontal tiling**. |
| **`.image`** | **Photo Sizing** | **Fixed dimensions** (`180x180px`). |
| **`.Add`** | **Button Appearance** | **Solid blue** background. |
| **`.mutual-picture`** | **Icon Shape** | **`border-radius: 90px;`** makes it **circular**. |

---

## **Best Practice Recommendation**

For **superior responsiveness** and **cleaner spacing**, **replace** `inline-block` by applying **Flexbox** to the `<body>` element:

```css
body {
    **display: flex;**
    **gap: 20px;** /* Creates uniform spacing between cards */
}