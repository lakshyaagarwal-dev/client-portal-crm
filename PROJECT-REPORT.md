# Client Portal System (CRM) — Project Report

**Task ID:** WD-CRM-006  
**Company:** Data Alcott Systems  
**Project type:** Frontend-only web development internship project

## 1. Objective
The objective of this project is to develop a responsive self-service Client Portal System that gives clients and administrators one central place to view project progress, manage profile details, access shared documents, raise support requests, review invoices and communicate with account managers.

## 2. Technology Used
- **HTML5:** Semantic structure for login, navigation, dashboard, forms and data views.
- **CSS3:** Responsive layouts, reusable interface components, status indicators and mobile styling.
- **JavaScript:** Client-side navigation, role-based screens, form handling, project and ticket workflows, document metadata handling and localStorage persistence.
- **Browser localStorage:** Stores demo records in the browser without requiring a database or backend.

## 3. Key Features
1. **Login/Register demonstration:** Client and administrator role selection with demo credentials.
2. **Dashboard:** Summary cards, project activity chart, recent activity, project overview and quick actions.
3. **Profile management:** View and update name, email, company and phone details.
4. **Project tracking:** View project owners, statuses, progress percentages and due dates; administrators can add projects.
5. **Document centre:** Select files and add their metadata to the portal's document list.
6. **Support/helpdesk:** Create support tickets and allow the administrator demo view to resolve them.
7. **Invoices and billing:** View invoice history, payment status, totals and a printable invoice view.
8. **Messages:** Send and view messages in a simple account-manager conversation interface.
9. **Admin panel:** Review projects, client sample records and support requests.
10. **Responsive design:** Desktop, tablet and mobile layouts.

## 4. Learning Outcomes
The project demonstrates practical use of semantic HTML, CSS Grid and Flexbox, responsive media queries, JavaScript DOM manipulation, event delegation, array/object data modelling, form validation, browser localStorage, dynamic UI rendering and basic role-based interface design.

## 5. Challenges and Limitations
The main challenge was representing a multi-module CRM in a frontend-only application while keeping navigation, sample data and user interactions consistent. Reusable rendering functions and a shared JavaScript data object were used to keep the modules organised. Since no backend or database is part of the assignment, the login is a demonstration rather than secure authentication, records are stored only in the current browser, and document upload stores metadata rather than the actual file contents. Real payment processing, server-side messaging and multi-user synchronisation are outside the scope of this prototype.

## 6. Conclusion
The completed prototype provides a single responsive interface for common client-portal workflows. It fulfils the frontend scope of the WD-CRM-006 task and can be extended with a secure backend, database, cloud file storage and real notification services in a future version.
