# 🌐 Todo App – Finals_Q2 (Frontend)

This is the frontend for the Todo application, built using React + TypeScript (Vite).  

---

# 🚀 Project Overview

The frontend enables users to:

- Add, update, and remove todos  
- Track and manage task status  
- Follow a structured workflow (Focus-Flow)  
- Detect tampering on the backend  
- Perform proof-of-work validation before submission  

---

# 🧩 Architecture Summary

The frontend is organized with a component-driven structure:

- Pages → TodoPage, AboutPage  
- Components → TodoList, TodoItem, AddTodoForm, EditTodoModal  
- Context API → Manages global state (TodoContext)  
- Custom Hook → useTodos for reusable logic  

### Key Design Patterns

- Modular, component-based design  
- Global state with Context API  
- Reusable custom hooks  
- Immutable updates for reliable state changes  

---

# ⚙️ Setup Instructions

cd TodoAppFrontend  
npm install  
npm run dev  

Application runs at:  

http://localhost:5173

---

# 📦 Dependencies

The frontend relies on the following libraries:

npm install react-router-dom  
npm install react-hook-form  

- react-router-dom → For page navigation  
- react-hook-form → For efficient form handling and validation  

---

# 🔥 Core Features

- Routing using React Router  
- Global state management with Context API  
- Forms managed with react-hook-form  
- Immutable updates using .map() and .filter()  
- Theme support  

---

# 🧠 Advanced Features

## Focus-Flow System

- Limit of 5 active tasks at a time  
- Tasks must be completed in FIFO order  
- Completed tasks automatically remove themselves after 15 seconds  

---

## Blockchain Validation

- Calls backend endpoint /verify  
- Displays:

REDACTED / TAMPERED

if chain integrity is compromised  

---

## Proof-of-Work

- Frontend performs mining before submitting a todo  

SHA256(title | nonce) must start with "00"

- Backend validates the proof  

---

# 🧪 Technical Fixes & Improvements

### Incorrect delete logic

setTodos(prev => prev.filter(t => t.title !== id));

✔️ Corrected:

setTodos(prev => prev.filter(t => t.id !== id));

---

### Incorrect update logic

const updated = todos.filter(...);

✔️ Corrected:

setTodos(prev => prev.map(t => t.id === updated.id ? updated : t));

---

### Improper key usage

key={index}

✔️ Corrected:

key={t.id}

---

# 📌 Summary

This frontend showcases:

- Modern React development patterns  
- Efficient form handling with react-hook-form  
- Clean and reliable state management  
- Advanced features like blockchain verification and proof-of-work  

---

# 👨‍💻 Author

Alexander C. Hoybia
