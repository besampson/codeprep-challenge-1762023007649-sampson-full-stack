# codeprep-challenge-1762023007649-sampson-full-stack

# Coding Challenge

## Problem Description
Hello Bryce! This challenge is designed for a full stack position and is intended to assess your skills at the junior level. You will build a simple web application that allows users to manage a list of tasks. 

## Requirements
1. Create a front-end application using React that allows users to:
   - View a list of tasks.
   - Add a new task to the list.
   - Delete a task from the list.
2. Implement a basic back-end using Node.js and Express that provides the following API endpoints:
   - `GET /api/tasks` to retrieve the list of tasks.
   - `POST /api/tasks` to add a new task.
   - `DELETE /api/tasks/:id` to delete a task by its ID.
3. Use a simple in-memory data structure to store tasks instead of a database.
4. Ensure that the front-end and back-end can communicate properly.

## Technical Specifications  
- The front-end should be built with React and should utilize hooks.
- The back-end should be built with Node.js and Express.
- Use JSON for data exchange between the front-end and back-end.
- The application should be styled using basic CSS or a library of your choice (like Bootstrap).

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const app = express();
const cors = require('cors');

app.use(cors());
app.use(express.json());

let tasks = [{ id: 1, title: "Sample Task" }];

app.get('/api/tasks', (req, res) => {
    res.json(tasks);
});

app.post('/api/tasks', (req, res) => {
    const newTask = {
        id: tasks.length + 1,
        title: req.body.title
    };
    tasks.push(newTask);
    res.status(201).json(newTask);
});

app.delete('/api/tasks/:id', (req, res) => {
    const taskId = parseInt(req.params.id);
    tasks = tasks.filter(task => task.id !== taskId);
    res.status(204).send();
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### File 2: `App.js`
```javascript
import React, { useState, useEffect } from 'react';
import './App.css';

function App() {
    const [tasks, setTasks] = useState([]);
    const [taskTitle, setTaskTitle] = useState('');

    useEffect(() => {
        fetch('http://localhost:5000/api/tasks')
            .then(response => response.json())
            .then(data => setTasks(data));
    }, []);

    const handleAddTask = () => {
        fetch('http://localhost:5000/api/tasks', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ title: taskTitle }),
        })
        .then(response => response.json())
        .then(newTask => {
            setTasks([...tasks, newTask]);
            setTaskTitle('');
        });
    };

    const handleDeleteTask = (id) => {
        fetch(`http://localhost:5000/api/tasks/${id}`, {
            method: 'DELETE',
        }).then(() => {
            setTasks(tasks.filter(task => task.id !== id));
        });
    };

    return (
        <div className="App">
            <h1>Task Manager</h1>
            <input 
                type="text" 
                value={taskTitle} 
                onChange={(e) => setTaskTitle(e.target.value)} 
                placeholder="Add new task" 
            />
            <button onClick={handleAddTask}>Add Task</button>
            <ul>
                {tasks.map(task => (
                    <li key={task.id}>
                        {task.title} 
                        <button onClick={() => handleDeleteTask(task.id)}>Delete</button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

### File 3: `App.css`
```css
.App {
    font-family: Arial, sans-serif;
    margin: 20px;
}

input {
    margin-right: 10px;
}

button {
    margin-left: 10px;
}

ul {
    list-style-type: none;
    padding: 0;
}
```

## Sample Data (if applicable)
You may start with the following initial task data:
```json
[
    { "id": 1, "title": "Sample Task" }
]
```

## Evaluation Criteria
- Code quality and organization.
- Proper use of React hooks and API integration.
- Functionality of the application and handling of API requests.
- Ability to manage state effectively.

## Submission Instructions
Please submit your code as a zip file containing all the necessary files. Ensure that your application is runnable by including instructions for setup and execution.