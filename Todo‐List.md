# 📝 Todo List (HTML • CSS • JavaScript with Local Storage)

A simple, responsive **Todo List** web app that saves tasks in the browser’s  
local storage so they remain even after the page is refreshed.

---

## 🌟 Features
- **Task Table View** – All tasks are displayed in a clean HTML table.
- **Add / Edit / Delete** – Add new tasks, update existing ones, or remove them completely.
- **Local Storage** – Data is persisted in the browser, no backend required.
- **Status Toggle** – Mark tasks as complete or incomplete.

---

## 🧭 User Flow (Quick Guide)

1. **Landing Page**  
   - Opens to a table showing all current tasks.  
   - Each row displays: *Task Name*, *Status*, and action buttons (*Edit*, *Delete*).

2. **Add Task**  
   - Click the **➕ Add Task** button (or a form at the top).  
   - A small modal / form appears to enter a task name and optional notes.  
   - On Save:
     - Task is inserted as a new row in the table.
     - Data is stored in `localStorage`.

3. **Edit Task**  
   - Click **Edit** beside the task you want to modify.  
   - The same modal/form opens, pre-filled with the current details.  
   - Update the text and click **Save Changes**.  
   - The table updates instantly and local storage is refreshed.

4. **Delete Task**  
   - Click **Delete** on the chosen row.  
   - A confirmation prompt appears (to prevent accidental deletes).  
   - On confirm, the row is removed from the table and local storage.

5. **Automatic Persistence**  
   - Refreshing or closing the page keeps your tasks intact.  
   - Data only changes when you Add, Edit, or Delete.

---

## 🚀 Local Setup
```bash
git clone https://github.com/<your-username>/todo-list.git
cd todo-list
# open index.html in a browser
