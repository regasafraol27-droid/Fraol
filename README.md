# Student Grade Management System (SGMS)

A pure HTML5 multi-page prototype designed to simulate a complete university grading, course enrollment, and student management workflow without requiring a backend server or database.

---

## 📂 Project Structure

```text
SGMS/
├── index.html                     # Landing page / Role selector
├── README.md                      # Project documentation and guide
├── assets/
│   ├── images/                    # Logos, profile placeholders, and icons
│   ├── audio/                     # System audio notifications (optional)
│   └── video/                     # Demo or tutorial videos (optional)
└── pages/
    ├── auth/
    │   ├── login.html             # Multi-role system login form
    │   └── forgot-password.html   # Password recovery interface
    ├── admin/
    │   ├── admin-dashboard.html   # Admin system overview and audit logs
    │   ├── manage-students.html   # Student registration and roster management
    │   ├── manage-instructors.html# Instructor assignment and faculty roster
    │   └── manage-courses.html      # Course creation and credit hour tracking
    |       manage -user.html          
    ├── instructor/
    │   ├── instructor-dashboard.html # Instructor class overview and reviews
    │   ├── enter-grades.html      # Numerical grade entry table (assignments/exams)
    │   └── grade-records.html     # Submitted grade history and grade sheets
    └── student/
        ├── student-dashboard.html # Student personal academic summary
        ├── grade-report.html      # Semester transcript and GPA breakdown
        └── request-review.html    # Form to submit grade review requests