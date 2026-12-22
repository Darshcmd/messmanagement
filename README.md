
# VIT Mess Management System

![GitHub Repo stars](https://img.shields.io/github/stars/Darshcmd/messmanagement?style=social)
![GitHub issues](https://img.shields.io/github/issues/Darshcmd/messmanagement)
![GitHub license](https://img.shields.io/github/license/Darshcmd/messmanagement)
![GitHub last commit](https://img.shields.io/github/last-commit/Darshcmd/messmanagement)

A **full-stack hostel mess management system** for VIT students to view weekly mess menus, laundry schedules, and manage user access through authentication.

---

## Features

- **User Authentication** — Admin and student logins
- **Role-Based Views** — Different content for admins and students
- **Weekly Mess Menu** — Rotating menus by gender
- **Laundry Schedule** — View hostel laundry status
- **Admin Panel** — Manage users, menus, and schedules
- **Responsive UI** — Works on desktop and mobile

<p align="center">
  <img src="docs/images/01-menu-tiffins.png" alt="A cupboard of tiffin stacks sorted by Men or Women and Veg or Non-Veg; a small black creature carries off one seven-tier stack tagged week 2, one tier per day" width="100%">
</p>

*Gender, food category and week pick one stack: seven days of breakfast, lunch, snacks and dinner.*

<p align="center">
  <img src="docs/images/02-laundry-line.png" alt="A looping clothesline with garments numbered 2 to 7; a small black creature on a stool drops the room 512 bundle into the day 3 sack, marked rooms 356 to 541, which comes back on days 10, 17 and 24" width="100%">
</p>

*Your room number is matched to a room range to find your laundry days. Shown: Hostel A, room 512.*

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Vite |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Authentication | Session-based |
| Styling | CSS / SCSS |

---

## Project Structure

```
messmanagement/
├── backend/             # Express.js API Server
│   ├── index.js         # Entry point
│   ├── mysql.js         # MySQL connector
│   └── routes/          # API routes
├── frontend/            # React + Vite app
│   ├── src/             # Source files
│   └── vite.config.js   # Vite config
├── database/            # Database schema & data
│   └── init.sql         # Initialization script
└── README.md
```

<p align="center">
  <img src="docs/images/03-serving-hatch.png" alt="A serving hatch with one big pot labelled MySQL; the admin ladles SQL in from one side while a student opens a tap marked refresh to fill a steel thali on the other" width="100%">
</p>

*Admin and students share one MySQL database: SQL changes go in on one side, and students see them on the next load or refresh.*

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Darshcmd/messmanagement.git
cd messmanagement
```

### 2. Install Dependencies

**Backend**
```bash
cd backend
npm install
```

**Frontend**
```bash
cd frontend
npm install
```

### 3. Configure MySQL Database

Start your MySQL server, then run the initialization script:

```sql
SOURCE database/init.sql;
```

Create a `.env` file inside `backend/`:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=messmanagement
PORT=4000
```

### 4. Run the Application

**Backend**
```bash
cd backend
node index.js
```

**Frontend**
```bash
cd frontend
npm run dev
```

Open your browser at `http://localhost:3000`

---

## Default Login Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Student | `student1` | `student123` |

<p align="center">
  <img src="docs/images/04-laundry-chute.png" alt="A laundry chute with login at the top splitting in two; a small black creature sets the role lever so the bundle slides to the student side with a single thali instead of the admin side with a tall pile of thalis and a pot" width="100%">
</p>

*One login, two dashboards: students get one week's menu and their hostel's laundry schedule, admins get every entry plus the SQL panel.*

---

## Future Enhancements

- JWT authentication for secure login
- User profile management
- Real-time notifications for menu and laundry changes
- Analytics dashboard for admin
- Mobile app (iOS/Android)
- Email alerts for schedule updates

---

## Contributing

1. Fork the repository
2. Create a new branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m 'Add feature'`
4. Push to the branch: `git push origin feature-name`
5. Open a Pull Request

---

## Troubleshooting

**Port 3000 or 4000 in use** — Change ports in `vite.config.js` or `backend/.env`

**Database connection fails** — Ensure MySQL is running and `.env` credentials are correct

**Frontend not loading** — Run `npm install` again and restart the dev server

---

## License

This project is for educational purposes at VIT Vellore.

---

## Contact

**Developer:** Darsh Soni  
**GitHub:** [@Darshcmd](https://github.com/Darshcmd)  
**Email:** soni.darsh2004@gmail.com

Illustrations in the style of [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) by Ian (MIT).
```
