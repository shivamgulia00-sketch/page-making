## 📁 File Structure

.
├── i.css
└── README.md


---

## 🎨 CSS Components Explained

### 1. Global Reset
```css
* {
    margin: 0px;
    padding: 0px;
}
Removes default margin and padding from all HTML elements.

Helps maintain consistent styling across browsers.

2. Navigation Bar (.bar)
.bar {
    background-color: rgb(150, 185, 215);
    padding: 20px;
}
Creates a horizontal navigation bar.

Uses a light blue background with padding.

Navigation Links (.bar a)
.bar a {
    text-decoration: none;
    color: aliceblue;
    padding: 10px;
}
Removes underline from links.

Sets link color to aliceblue.

Adds spacing around links.

3. Card Component (.card)
.card {
    background-color: rgb(184, 184, 87);
    width: 300px;
    height: 350px;
    padding: 10px;
    display: inline-block;
}
Used to display content in a card-like box.

Fixed width and height.

Inline-block allows multiple cards to appear side by side.

4. Image Styling (.img)
.img {
    width: 90%;
    height: 80%;
    padding: 10px;
}
Controls image size inside a container.

Adds internal spacing for better appearance.

5. Table Styling (.tab)
.tab {
    background-color: rgb(220, 184, 138);
    width: 60%;
    padding: 10px;
    text-align: center;
}
Styles tables with a light brown background.

Centers text inside table cells.

Sets table width to 60% of the container.

6. Table Borders (tr, th, td)
tr, th, td {
    border: 1px solid;
}
Adds borders to table rows, headers, and data cells.

Improves table readability.

🚀 How to Use
Link the CSS file in your HTML:

<link rel="stylesheet" href="i.css">
Use the defined classes in your HTML elements:

<div class="bar">
    <a href="#">Home</a>
    <a href="#">About</a>
</div>

<div class="card">
    <img class="img" src="image.jpg" alt="Sample Image">
</div>
📌 Notes
This stylesheet is suitable for beginners learning CSS layouts.

Colors and sizes can be easily customized.

Ensure class names match exactly in your HTML.

📄 License
This project is open for educational and personal use.


---

If you want, I can also:
- Simplify it for **exam submission**
- Add **screenshots section**
- Convert it into a **professional GitHub README**

Just tell me 👍

## 📁 Project Structure

.
├── i.html # Main HTML file
├── i.css # Stylesheet
└── README.md # Project documentation


---

## 🌐 Description of the Webpage

The webpage consists of the following sections:

### 1. Navigation Bar
- Contains links: **Home**, **Class**, and **About**
- Styled using CSS with background color and padding
- Links are displayed horizontally

---

### 2. Card Section
- Displays **three cards**
- Each card contains:
  - An image of a BMW car
  - Car name/model
  - A **View Info** button
- Cards are aligned side-by-side using `inline-block`

---

### 3. Information Section
- Includes a heading titled **Information**
- Contains a paragraph with sample text
- A **Submit** button is provided

---

### 4. Table Section
- Displays BMW models in tabular form
- Table columns:
  - Name
  - Model
- Table has borders for better readability

---

## 🧩 Technologies Used

- **HTML5** – For structuring the webpage  
- **CSS3** – For styling and layout

---

## 🖼️ Features

- Clean and simple layout
- Card-based design
- Responsive meta tag included
- Beginner-friendly code structure

---

## 🚀 How to Run the Project

1. Download or copy all project files.
2. Make sure `i.html` and `i.css` are in the same folder.
3. Open `i.html` in any modern web browser.

---

## 📝 Notes

- Image URLs are loaded directly from the internet.
- Class names in HTML are styled through the linked CSS file.
- Suitable for **learning HTML & CSS basics** or **college assignments**.

---

## 📄 License

This project is created for educational purposes and can be freely used or modified.
