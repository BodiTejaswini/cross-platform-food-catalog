# 🍱 Cross-Platform Food Catalog

A responsive food catalog application built using **React Native and Expo**, designed to work across Android, iOS and Web.

\<p align="left">   \<a href="[https://snack.expo.dev/@b-tejaswini/d7f5aa](https://snack.expo.dev/@b-tejaswini/d7f5aa)">     \<img src="[https://img.shields.io/badge/🚀\_Live_Demo-8055E8?style=for-the-badge](https://img.shields.io/badge/🚀_Live_Demo-8055E8?style=for-the-badge)" alt="Live Demo"/>   \</a>   \<img src="[https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" alt="React Native"/>   \<img src="[https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white](https://img.shields.io/badge/Expo-000020?style=for-the-badge\&logo=expo\&logoColor=white)" alt="Expo"/>   \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript"/> \</p>

---

## 🌟 Project Overview

The Cross-Platform Food Catalog is a single-page application that allows users to browse food categories, explore products and manage selected items through a shared cart.

The application provides responsive layouts for mobile and web platforms.

## ✨ Features

- **Category Navigation**

  - Mobile: Horizontal category panel at the top.
  - Web: Category panel on the left.

- **Scroll Synchronization**

  - Automatically updates the active category while scrolling.
  - Clicking a category scrolls to its corresponding section.

- **Shopping Cart**

  - Uses React Context API for shared cart state.
  - `+` adds an item.
  - `+` changes to `−` after adding.
  - `−` removes the item.
  - Bottom cart summary displays selected item count and total.

- **Responsive Design**

  - Product layout adapts to mobile and web screens.

- No external UI library is required.

## 🛠️ Technologies Used

| Technology        | Purpose                    |
| ----------------- | -------------------------- |
| React Native      | User interface             |
| Expo              | Cross-platform development |
| JavaScript        | Application logic          |
| React Context API | Shared cart state          |

## 🚀 Live Demo

Explore the application through Expo Snack:

[**Open Cross-Platform Food Catalog**](https://snack.expo.dev/@b-tejaswini/d7f5aa)

The Snack provides Android, iOS and Web previews.

## 📸 Screenshots

Screenshots can be added here to demonstrate the mobile and web interfaces.

## 💻 Run Locally in VS Code

### 1. Install Node.js

Install a current LTS version of Node.js if it is not already installed.

### 2. Open the project

Open the `cross_platform_food_catalog` folder in VS Code.

### 3. Install dependencies

```bash
npm install
```

### 4. Start Expo

```bash
npx expo start
```

For web:

```bash
npx expo start --web
```

For Android/iOS with Expo Go, scan the QR code displayed by Expo.

## 📱 Create the Required Expo Snack

The assignment specifically asks for an Expo Snack.

1. Open [https://snack.expo.dev/](https://snack.expo.dev/)
2. Sign in to Expo.
3. Create a new Snack.
4. Replace `App.js` with the `App.js` from this project.
5. Set the project dependencies/package.json to match the included `package.json` if Snack asks for dependencies.
6. Select Android, iOS and Web in the Snack preview.
7. Wait until the preview shows no errors.
8. Save the Snack.
9. Use the Share option and copy the Snack URL.
10. Submit that URL as the solution link.

Snack supports Android, iOS and Web previews and provides an in-browser Expo development environment.

## ✅ Suggested Test Checklist

### Mobile

- [ ] Categories appear at the top.
- [ ] Swipe categories horizontally.
- [ ] Tap a category and verify the content scrolls to it.
- [ ] Scroll products and verify the active category changes.
- [ ] Tap `+` on an item.
- [ ] Verify it changes to `−`.
- [ ] Verify the cart summary appears.
- [ ] Tap `−` and verify the item is removed.

### Web

- [ ] Categories appear on the left.
- [ ] Scroll the page.
- [ ] Verify the selected category follows the visible section.
- [ ] Click a category and verify the page scrolls to that section.
- [ ] Add/remove products and verify the shared cart state.

## 📝 Important Note About the Figma Reference

The supplied Figma URL could not be fetched in the development environment. Therefore, the implementation follows the written requirements and uses a clean food-ordering visual style.

If pixel-level matching to the Figma design is required, compare the Snack preview with the Figma design and adjust colors, spacing, typography and assets.

## 📂 Project Structure

```text
cross_platform_food_catalog/
├── App.js
├── app.json
├── package.json
└── README.md
```

---

**Built with React Native, Expo and JavaScript.** 💜
