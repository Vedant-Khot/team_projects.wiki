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
