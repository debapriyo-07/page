# page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Daily Planner</title>
    <style>
        body {
            margin: 0;
            height: 100vh;
            background: #2463d3;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: Arial, sans-serif;
        }

   .container {
            background: white;
            width: 420px;
            padding: 20px;
            border-radius: 10px;
        }

   .input-box {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

  .input-box input {
            flex: 1;
            padding: 10px;
            font-size: 16px;
            border-radius: 6px;
            border: 1px solid #ccc;
        }

  .input-box button {
            padding: 10px 20px;
            background: #2463d3;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }

   ul {
            list-style: none;
            padding: 0;
        }

   li {
            background: #cfe6ea;
            padding: 12px;
            margin-bottom: 10px;
            border-radius: 6px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

   .delete {
            background: #1b2a8a;
            color: white;
            border: none;
            padding: 6px 10px;
            border-radius: 6px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="input-box">
        <input type="text" id="taskInput" placeholder="Enter task">
        <button onclick="addTask()">Add</button>
    </div>

   <ul id="taskList"></ul>
</div>

<script>
    function addTask() {
        const input = document.getElementById("taskInput");
        const taskText = input.value.trim();

        if (taskText === "") return;

        const li = document.createElement("li");
        li.innerHTML = `
            ${taskText}
            <button class="delete" onclick="this.parentElement.remove()">🗑</button>
        `;

        document.getElementById("taskList").appendChild(li);
        input.value = "";
    }
</script>

</body>
</html>
