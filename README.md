# UniTrack | Academic Progress Dashboard

**UniTrack** is a clean, responsive, single-page academic dashboard designed to help students monitor their attendance, grades, upcoming activities, and campus updates in one place.

---

## ✨ Features

* **Responsive Navigation:** Sticky-ready top navigation bar with smooth anchor links (`Home`, `Student`, `Progress`, `Grades`, `Updates`).
* **Hero Banner:** Welcoming introduction paired with a custom-styled hero image.
* **Quick Summary Cards:** At-a-glance metrics displaying overall attendance, current CGPA, and total enrolled subjects.
* **Student Profile Card:** Highlights key student details including roll number, course, academic year, and institution (`DR.RVR NRI University`).
* **Learning Progress & Highlights:**
  * Visual progress bars tracking subject-wise attendance.
  * Highlight cards showcasing top-performing subjects and grades.
* **Detailed Subject Breakdown:** Complete list of enrolled courses with individual marks and letter grades.
* **Upcoming Activities & Noticeboard:** Keeps students informed about important deadlines, workshops, exams, and campus news.
* **Mobile-Friendly Design:** Built with CSS Grid, Flexbox, and media queries to adapt seamlessly across desktop, tablet, and mobile screens.

---

## 🛠️ Technologies Used

* **HTML5:** Semantic structure (`<header>`, `<nav>`, `<section>`, `<footer>`).
* **CSS3:** Internal stylesheet utilizing CSS Grid, Flexbox, custom color palette (`#174d3d` forest green, `#e6c76b` gold, and `#f5f3e9` cream), and responsive `@media` queries.

---

## 🚀 Getting Started

Since this project uses pure HTML and CSS with no external dependencies or build tools, running it is straightforward:
#Name: Shaik Afifa
#Roll no. 26001417
1. **Download or Clone** the repository:
   ```bash
   git clone https://github.com
   ```
2. **Navigate** to the project folder:
   ```bash
   cd unitrack
   ```
3. **Open the file:** Double-click `index.html` to open it directly in any modern web browser (Chrome, Edge, Firefox, Safari).

---

## 🎨 Customization

To personalize the dashboard with your own academic data:

1. Open `index.html` in any code editor (e.g., VS Code).
2. **Student Details:** Locate the `<section class="student-card">` block and update the name, roll number, course, and college.
3. **Attendance Bars:** Under `<div class="progress-layout">`, adjust the text and the inline `style="width:XX%"` property on each `<span>` inside `.bar` to reflect updated percentages.
4. **Grades & Notices:** Edit the text inside the `#grades` and `#updates` sections as new results or announcements arrive.

---

## 📄 License

This project is open-source and available for personal and educational use.
