DAY-4-ASSIGNMENT
<img width="955" height="551" alt="image" src="https://github.com/user-attachments/assets/cc9b9b65-bc9b-4406-a3e7-41288f27a0e2" />

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Student Planner</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f9;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 700px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,.1);
        }

        h1 {
            text-align: center;
            color: #2c3e50;
        }

        input, select {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
        }

        button {
            width: 100%;
            padding: 12px;
            background: #007bff;
            color: white;
            border: none;
            cursor: pointer;
            border-radius: 5px;
        }

        button:hover {
            background: #0056b3;
        }

        ul {
            list-style: none;
            padding: 0;
        }

        li {
            background: #ecf0f1;
            margin-top: 10px;
            padding: 10px;
            border-radius: 5px;
        }

        .high { border-left: 5px solid red; }
        .medium { border-left: 5px solid orange; }
        .low { border-left: 5px solid green; }
    </style>
</head>
<body>

<div class="container">
    <h1>Smart Student Planner</h1>

    <input type="text" id="title" placeholder="Assignment Title">

    <input type="date" id="date">

    <select id="priority">
        <option>High</option>
        <option>Medium</option>
        <option>Low</option>
    </select>

    <button onclick="addTask()">Add Assignment</button>

    <ul id="tasks"></ul>
</div>

<script>
function addTask() {

    let title = document.getElementById("title").value;
    let date = document.getElementById("date").value;
    let priority = document.getElementById("priority").value;

    if(title === "" || date === ""){
        alert("Please complete all fields.");
        return;
    }

    let li = document.createElement("li");

    li.className = priority.toLowerCase();

    li.innerHTML =
        "<strong>" + title + "</strong><br>" +
        "Due: " + date + "<br>" +
        "Priority: " + priority;

    document.getElementById("tasks").appendChild(li);

    document.getElementById("title").value = "";
    document.getElementById("date").value = "";
}
</script>

</body>
</html>
