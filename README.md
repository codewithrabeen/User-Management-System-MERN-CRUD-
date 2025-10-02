#  User Management System (MERN CRUD)

A simple **User Management System** built with **React (frontend)** and **Node.js/Express + MongoDB (backend)**.  
It allows you to **Add, View, Update, and Delete users** with a clean UI and notifications.

---

##  Features
- Add new users with **name, email, age, and address**
- View all users in a stylish table
- Update user details
- Delete user with confirmation
- Toast notifications for success & error
- Loading spinner for async operations
- Tooltips on action buttons (Edit & Delete)

---

##  Tech Stack
- **Frontend:** React, Axios, React Router, React Hot Toast, FontAwesome Icons  
- **Backend:** Node.js, Express, MongoDB  
- **Styling:** CSS (custom styles for forms, tables, tooltips)

---

##  Project Structure
```
/client
   ├── src/
   |   |   adduser/
   │   │   ├── AddUser.jsx
   │   │   └── adduser.css
   |   |   getuser/ 
   │   │   ├── User.jsx
   │   │   └── User.css
   |   |   updateusers/   
   │   │   ├── UpdateUser.jsx
   │   │   └── updateuser.css
   |   ├── App.css
   |   ├── App.jsx 
   │   └── Index.jsx
/server
   ├── controllers/userController.js
   ├── models/useModel.js
   ├── routes/userRoutes.js
   ├── index.js
```
---

##  Installation & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/codewithrabeen/user-management.git
cd user-management
```

### 2️⃣ Backend Setup
```bash
cd server
npm install
```
- Create a `.env` file:
  ```env
  PORT=8000
  MONGO_URI=mongodb://127.0.0.1:27017/userdb
  ```
- Run backend:
  ```bash
  npm start

  ```

### 3️⃣ Frontend Setup
```bash
cd client
npm install
npm start
```

Frontend will run at: `http://localhost:3000`  
Backend will run at: `http://localhost:8000`

---

##  API Endpoints

| Method | Endpoint                    | Description         |
|--------|-----------------------------|---------------------|
| GET    | /api/users                  | Get all users       |
| GET    | /api/users/:id              | Get user by ID      |
| POST   | /api/users                  | Create new user     |
| PUT    | /api/users/:id              | Update user by ID   |
| DELETE | /api/users/:id              | Delete user by ID   |

---

##  Example User Data
```json
{
  "name": "Aarav Sharma",
  "email": "aarav.sharma@example.com",
  "age": 24,
  "address": "Kathmandu, Nepal"
}
```

```json
{
  "name": "Priya Koirala",
  "email": "priya.koirala@example.com",
  "age": 27,
  "address": "Pokhara, Nepal"
}
```

---

##  Screenshots
User List Page
![Uers List Page](image.png)
![Add new User Page](image-1.png)
![Update User Page](image-2.png)



