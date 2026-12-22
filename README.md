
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
  <img src="docs/images/01-week-of-thalis.png" alt="Seven steel thalis seen from above, Monday to Sunday, beside an order slip ticked Men, Veg and Week 1. Each plate names three lunch dishes, from rajma curry, veg pulao and butter milk on Monday to paneer butter masala, dum veg biryani and mint butter milk on Sunday" width="100%">
</p>

*Gender, food category and week pick the menu. Shown: three dishes from each lunch in the seed data; the plates are illustrative.*

<p align="center">
  <img src="docs/images/02-laundry-month.png" alt="Hostel A's laundry month as five clotheslines. Each garment is a day, and each column is a room range. A key tagged A-512 marks rooms 356 to 541, whose days 3, 10, 17 and 24 are highlighted. Days 1, 8, 15, 22 and 29 to 31 have bare pegs" width="100%">
</p>

*Your room number is matched to a room range to find your laundry days. Shown: Hostel A from the seed data, with room 512; bare pegs are days with no laundry.*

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
  <img src="docs/images/03-one-store-two-views.png" alt="A two-tier steel tiffin carrier labelled MySQL holds mess_menu, 56 rows, and laundry_schedule, 162 rows. On the student side sit one plate and one folded cloth, for 1 menu and 1 hostel; on the admin side, stacks for 8 menus and 7 hostels. A ladle marked writes with SQL tips into the carrier" width="100%">
</p>

*Both views read the same two tables. Students see one week's menu and one hostel's laundry; admins see every entry and make changes with SQL. Counts are from the seed data.*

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
```
