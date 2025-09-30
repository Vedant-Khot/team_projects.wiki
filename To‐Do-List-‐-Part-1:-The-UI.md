
# 📌 Create the Static To-Do List Interface

---

## 📝 Description
Build the **visual structure and layout** of our To-Do List application.  
This task focuses purely on:
- **HTML** → for the content and structure.
- **CSS** → for all the styling and visual appeal.

---

## ✨ Features
*   A main "card" or container for the app.
*   A prominent title.
*   An input field and "Add" button for new tasks.
*   A list of pre-written example tasks.
*   Styling for completed vs. active tasks.

---

## 🚀 Detailed Steps

Follow these steps in order.

### 1. Project Setup
First, file structure is alredy provided.
```html
todo-list-app/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js   (for Part 2 onwards, when we add JS)
└── README.md       (optional, for documentation)
```
---

### 2. The App Container
This is the main box that will hold everything together.

*   **HTML**: In `<body>`, create a `<div>` with a class like `app-container`. All other elements will go inside this div.
*   **CSS**: Style `.app-container` to look like a centered card.
    *   Give it required width and it should be reponsive.
    *   Add a subtle `box-shadow` to make it lift off the page.
---
### 3. The Header
Simple and clear: the title of our app.

---
### 4. The Input Section
Where the user will eventually type their tasks.

*   **HTML**: After the `<h1>`, create a `<div>` with a class `input-section`. Inside it, add an `<input type="text">` and a `<button>`.



    ```html
    <div class="input-section">
      <input type="text" placeholder="Add a new task...">
      <button>Add</button>
    </div>
    ```
*   **CSS**: Style the `.input-section` to place the elements side-by-side.
    *   Use `display: flex;` on `.input-section`.
    *   Make the `<input>` fill most of the space. Style its `padding`, `border`, and `font-size`.
    *   Style the `<button>` with a `background-color`, `color`, and no `border`. Don't forget `cursor: pointer;`.
---
### 5. The Task List
This is the core of the app. We'll add some fake tasks in HTML to style them.

*   **HTML**: Create a `<ul>` with a class `task-list`. Inside, add a few `<li>` elements. For styling practice, give one `<li>` a class of `completed`.
    ```html
    <ul class="task-list">
      <li class="completed">
        <span>✅ Finish CSS tutorial</span>
        <button class="delete-btn">🗑️</button>
      </li>
      <li>
        <span>- Start the next project module</span>
        <button class="delete-btn">🗑️</button>
      </li>
    </ul>
    ```
*   **CSS**: Style the list to look clean and organized.
    *   For `.task-list`, remove the default bullets (`list-style: none;`) and padding.
    *   For each `<li>`, use `display: flex;`, `justify-content: space-between;`, and `align-items: center;` to align the text and button.
    *   Add `padding` and a `border-bottom` to each `<li>` to separate them.
    *   Style the `.completed span` with `text-decoration: line-through;` and a lighter `color`.
    *   Style the `.delete-btn` to be subtle. A transparent background and a red text color on hover is a nice touch.

---

## 🏆 Bonus Challenge (Optional)

*   Add a hover effect to the `<li>` elements (e.g., a slight background color change).
*   Import a custom font from [Google Fonts](https://fonts.google.com/) to use for your headers and body text.

---

## 📬 Submission
1. The file structure is provided , first clone it and then start working 
2.  Commit your `index.html` and `style.css` files into different folders with your name.
3. As this task is very small we cannot divide it into sub-tasks , everyone has to do whole task
4. Last date of submission is 2nd Oct 2025