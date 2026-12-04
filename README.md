Build a complete web-based ERP (Enterprise Resource Planning) system for an educational institute/school.

1. LANDING / SIGN-IN PAGE
- The sign-in page should be visually striking, with a large full-screen background showing a school campus.
- Generate or use an AI-created image of the school as the background.
- Include a clean login form (email/username and password), a "Forgot password" option, and role-based login for Admin, Principal, Teacher, Accountant, Staff, Student, and Parent.
- Add a smooth fade-in or subtle animation on load.

2. ERP DASHBOARD (after login)
Provide a sidebar navigation and a main dashboard with summary cards and charts for the following modules:

a) Student Management: admission and registration, student profiles (personal details, photo, guardian details, documents), class and section assignment, promotion and transfer certificates.
b) Academic Management: class and subject setup, timetable and period scheduling, syllabus and lesson plan tracking, homework and assignments.
c) Attendance: daily attendance for students and staff, leave requests and approvals, attendance reports and alerts for low attendance.
d) Examination and Results: exam schedules, mark entry, grade calculation, report cards, and result publishing.
e) Fees and Finance: fee structure setup, fee collection with receipts, due and overdue tracking, online payment integration, expense tracking, and income and expense reports.
f) Staff and HR: staff profiles, designations, salary and payroll records, leave management, and performance notes.
g) Library: book catalog, issue and return tracking, fines, and member management.
h) Transport: vehicle and route management, driver details, student route assignment.
i) Hostel: room allocation, hostel fees, and visitor records (if applicable).
j) Inventory and Assets: stock items, purchase records, and asset maintenance tracking.
k) Communication: announcements, SMS/email notifications to parents and staff, and event calendar.
l) Reports and Analytics: customizable reports, exportable to PDF and Excel, with charts for admissions, fees, attendance, and results.
m) Settings: school profile, academic year setup, user roles and permissions, and backup options.

3. ADDITIONAL REQUIREMENTS
- [Detail 1: to be added]
- [Detail 2: to be added]
- [Detail 3: to be added]

4. TECHNICAL REQUIREMENTS
- Responsive design that works on desktop, tablet, and mobile.
- Secure authentication with role-based access control.
- Clean, modern UI with consistent styling.
- Data validation on all forms.
- Search, filter, and pagination in all data tables.
- Store data in a structured database.
- Scalability and high availability: the system must support 100,000+ concurrent or registered users without crashing.
- Use load balancing, horizontal scaling, and database indexing/caching (e.g., Redis) to handle peak login traffic.
- Implement graceful error handling and fallbacks so that no single module failure brings down the whole application.
- Perform load testing (e.g., with k6 or JMeter) before release and document the results.
