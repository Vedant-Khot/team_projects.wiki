<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ajcho karbhar List</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>Todo List ✅</h1>
    <button id="addTaskBtn">➕ Add Task</button>

    <!-- Task Table -->
    <table>
      <thead>
        <tr>
          <th>Task</th>
          <th>Status</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody id="taskTable"></tbody>
    </table>
  </div>

  <!-- Modal Form -->
  <div id="taskModal" class="modal">
    <div class="modal-content">
      <h2 id="modalTitle">Add Task</h2>
      <input type="text" id="taskInput" placeholder="Enter task name">
      <textarea id="taskNotes" placeholder="Notes (optional)"></textarea>
      <button id="saveTaskBtn">Save</button>
      <button id="closeModal">Cancel</button>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>




body {
  font-family: Arial, sans-serif;
  background: #f6f3f4e2;
  margin: 0;
  padding: 50px;
}

.container {
  max-width: 600px;
  margin: auto;
  background: #8bffbd;
  padding: 20px;
  border-radius: 20px;
  box-shadow: 0 0 20px #e9a3a3;
}

h1 {
  text-align: center;
  color: #000000;
}

h2 {
  text-align: center;
  color: #4b05e4;
}

button {
  padding: 8px 15px;
  margin: 5px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}

#addTaskBtn {
  background: #5905e1;
  color: white;
}


#saveTaskBtn {
  background: #ff8605;
  color: white;
}


#closeModal {
  background: #ed2929;
  color: white;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: #f6f4f4;
  border-radius: 20px;
  margin-top: 15px;
}

th, td {
  border: 1px solid #dee186;
  padding: 10px;
  text-align: center;
}

tr:nth-child(even) {
  border: 1px solid ;
  background:#dee186;
}

.modal {
  display: none;
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: rgba(120, 117, 117, 0.67);
  justify-content: center;
  align-items: center;
}

.modal-content {
  background: rgb(61, 241, 211);
  padding: 20px;
  border-radius: 10px;
  width: 300px;
}

.modal input, .modal textarea {
  width: 90%;
  padding: 8px;
  margin: 8px 0;
  background-color: rgb(251, 251, 251);
}
   




let tasks = JSON.parse(localStorage.getItem("tasks")) || [];
let editIndex = null;

const taskTable = document.getElementById("taskTable");
const taskModal = document.getElementById("taskModal");
const taskInput = document.getElementById("taskInput");
const taskNotes = document.getElementById("taskNotes");
const saveTaskBtn = document.getElementById("saveTaskBtn");
const modalTitle = document.getElementById("modalTitle");

document.getElementById("addTaskBtn").onclick = () => openModal();
document.getElementById("closeModal").onclick = () => closeModal();

function openModal(isEdit = false, index = null) {
  taskModal.style.display = "flex";
  if (isEdit) {
    modalTitle.innerText = "Edit Task";
    taskInput.value = tasks[index].name;
    taskNotes.value = tasks[index].notes;
    editIndex = index;
  } else {
    modalTitle.innerText = "Add Task";
    taskInput.value = "";
    taskNotes.value = "";
    editIndex = null;
  }
}

function closeModal() {
  taskModal.style.display = "none";
}

saveTaskBtn.onclick = () => {
  const taskName = taskInput.value.trim();
  const taskNote = taskNotes.value.trim();
  if (!taskName) {
    alert("Task name required!");
    return;
  }

  if (editIndex !== null) {
    tasks[editIndex] = { ...tasks[editIndex], name: taskName, notes: taskNote };
  } else {
    tasks.push({ name: taskName, notes: taskNote, status: "Incomplete" });
  }

  localStorage.setItem("tasks", JSON.stringify(tasks));
  renderTasks();
  closeModal();
};

function renderTasks() {
  taskTable.innerHTML = "";
  tasks.forEach((task, index) => {
    let row = `<tr>
      <td>${task.name}<br><small>${task.notes || ""}</small></td>
      <td>
        <button onclick="toggleStatus(${index})">${task.status}</button>
      </td>
      <td>
        <button onclick="openModal(true, ${index})">Edit</button>
        <button onclick="deleteTask(${index})">Delete</button>
      </td>
    </tr>`;
    taskTable.innerHTML += row;
  });
}

function toggleStatus(index) {
  tasks[index].status = tasks[index].status === "Incomplete" ? "Complete" : "Incomplete";
  localStorage.setItem("tasks", JSON.stringify(tasks));
  renderTasks();
}

function deleteTask(index) {
  if (confirm("Are you sure you want to delete this task?")) {
    tasks.splice(index, 1);
    localStorage.setItem("tasks", JSON.stringify(tasks));
    renderTasks();
  }
}

// Initial Load
renderTasks();

