# Customization

This document explains all customization options for the website.

---

## 1️⃣ Change Channel Name

Edit the main heading in index.html:

<h1>Ignacy Tech</h1>

Replace Ignacy Tech with your own channel or brand name.

---

## 2️⃣ Change Text Under the Logo (Channel Description)

This text is displayed directly under the logo and channel name:

<p id="desc">Witaj na oficjalnej stronie kanału YouTube Ignacy Tech!</p>

---

## 3️⃣ Change Social Media Links

Update the URLs in the a tags in index.html.

YouTube  
href="https://www.youtube.com/channel/YOUR_CHANNEL_ID"

Discord  
href="https://discord.gg/YOUR_INVITE"

Instagram  
href="https://www.instagram.com/YOUR_USERNAME/"

GitHub Repository  
href="https://github.com/YOUR_USERNAME/YOUR_REPOSITORY"

---

## 4️⃣ Change Profile Image (Logo)

Replace the image file with your own logo or profile picture.

Rename the image file to your own file name with extension  
(for example: logo.png, profile.jpg).

Update the src attribute:

<img src="yourfilename.extension" class="logo">

The image file must be located in the same folder as index.html.

---

## 5️⃣ Change Page Title (Browser Tab)

Edit the title tag in the head section:

<title>Your Channel Name - Technology Channel</title>

This title is shown in the browser tab and search results.

---

## 6️⃣ Language Switch (PL / EN)

The language switch button is located in the top-right corner.

Language behavior is controlled by JavaScript at the bottom of index.html.

You can edit all translated texts directly in the language toggle function.

---

## 7️⃣ Dark / Light Mode

The theme toggle button is located in the top-left corner.

Dark mode uses a black background.

Light mode uses a white background.

Theme colors are defined using CSS variables.

---

## 8️⃣ Styling and Colors

All styles are defined inside the style section of index.html.

You can customize:
Background colors  
Text colors  
Button colors  
Font sizes  
Hover effects and animations  

No CSS framework is required.

---

## 9️⃣ Advanced Customization (Optional)

You can extend the project by:
Adding more languages  
Saving theme and language using localStorage  
Adding icons or animations  
Adding more social media buttons  

The project is intentionally simple and easy to modify.
