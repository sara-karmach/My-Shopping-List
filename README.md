# 🛒 My Shopping List

### A simple and intuitive way to organize your everyday shopping.

## 📌 Overview

**My Shopping List** is a lightweight and interactive web application developed with React, designed to make everyday shopping organization easier and more efficient.

The application allows users to create and manage a shopping list dynamically through a clean and user-friendly interface. Users can quickly add new items, remove existing ones, and keep track of the total number of items in their list.

Built with React, this project focuses on component-based development, state management, and interactive user experiences.

## ✨ Key Features

- **Add Items:** Quickly add new products to the shopping list.
- **Remove Items:** Delete individual items whenever needed.
- **Keyboard Interaction:** Add items using the Enter key or the action button.
- **Dynamic Item Counter:** Automatically displays the total number of items.
- **Empty State Handling:** Displays a dedicated message when the shopping list is empty.
- **Input Validation:** Prevents empty entries from being added.
- **Real-Time Updates:** Automatically refreshes the interface after every modification.
- **Simple User Interface:** Provides a clean and intuitive shopping management experience.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Building the interactive user interface. |
| JavaScript (ES6+) | Implementing application logic and user interactions. |
| CSS3 | Styling and designing the interface. |
| React Hooks (`useState`) | Managing application state. |
| HTML5 | Structuring the web application. |

## ⚙️ How It Works

The application uses React's `useState` Hook to manage two main state variables:

- **`article`**: Stores the current text entered in the input field.
- **`courses`**: Maintains the collection of shopping items added by the user.

### Main Functions

- **`ajouterArticle()`**: Validates the input and adds a new item to the shopping list.
- **`supprimerArticle(index)`**: Removes a specific item based on its position in the list.
- **`gererClavier(e)`**: Handles keyboard interactions and allows users to add items by pressing Enter.

The interface automatically reflects every state change, ensuring that the shopping list and item counter remain synchronized.

## Screenshots

![Shopping list](screenshots/home.png)



## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js
- npm

### Installation

**1. Clone the repository**

```bash
git clone URL_DU_DEPOT
```

**2. Navigate to the project directory**

```bash
cd nom-du-projet
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

## 🎯 Project Objectives

This project was developed to strengthen practical knowledge of React and explore the fundamentals of interactive front-end development.

It provides hands-on experience with:

- React Hooks and state management.
- Functional components.
- JavaScript functions and event handling.
- Controlled input fields.
- Dynamic list rendering.
- User input validation.
- Interactive user interface updates.

## 👩‍💻 Author

**Sara Karmach**

Front-End Development | React & JavaScript

---

*Built with React and a passion for creating simple, useful, and interactive web experiences.*

