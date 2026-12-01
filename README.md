# Student Result Management System

A simple browser-based Student Result Management System built with HTML, CSS, and JavaScript.

## Features

- Public home page to search for a student's result using Student ID
- Admin login
- Dashboard with student, course, and result statistics
- Add and delete student records
- Add and delete courses
- Enter, update, and delete student marks
- Automatic grade and GPA calculation
- Semester-wise result sheet and overall CGPA display
- Print-friendly result sheet
- Saves data in the browser using `localStorage`

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Use the Admin login to access management features.

### Demo Admin Login

- **Username:** `admin`
- **Password:** `admin123`

> This is a front-end demonstration project. The demo login is hardcoded in JavaScript and is not secure for real-world use. Data is stored in the current browser only; it is not shared between devices or users.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository's **Settings**.
3. Select **Pages** from the sidebar.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder.
6. Click **Save**.
7. Wait for GitHub Pages to publish the site. The website URL will appear in the Pages section.

## Project Structure

```text
Student-Result-Management-System/
├── index.html
├── README.md
└── .gitignore
```

## Notes

- The project currently uses sample student, course, and result data.
- Clearing browser storage may remove locally saved changes.
- A production version should use a backend, database, and secure authentication.
