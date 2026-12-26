# Moor Shivuk 2003: Field Service Management System

A Hebrew (right-to-left) web app in production at Moor Shivuk 2003, a company that services scent dispensers at customer sites. It is the successor to a desktop app that started as a university project at Ben-Gurion University.

This repository is a showcase. The source code is private; I'm happy to walk through it in an interview. **All data in the screenshots is invented.**

## The problem
Office staff and field technicians need one up-to-date picture: which sites and devices exist, what has to be treated and when, what to load on the vehicle, and which faults are open.

## What it does
- **Operations:** sites and devices, service rounds with a load calculation per scent, fault tracking, visit history with Excel export
- **Technicians (phone):** daily work order, site access instructions, visit reports with photos, fault reports, offline support
- **Customers:** an e-mail after each documented visit
- **Stock and contracts:** separate screens for production and marketing roles

## Tech
FastAPI, SQLAlchemy, PostgreSQL · React, TypeScript, Tailwind (installable PWA) · pytest, Vitest, Playwright · Docker and CI, hosted on Render

Role-based authorization on the server, hashed passwords and lockout after repeated failed logins.

## My part
I built it together with a partner, using Claude Code, for a business I also work in.

## Screenshots
### Office
![Operations home](screenshots/ops_home.png)
![Sites](screenshots/sites.png)
![Faults](screenshots/faults.png)
![Visit history](screenshots/visits.png)

### Field technician
<p>
<img src="screenshots/tech_home.png" width="260" alt="Today's work order">
<img src="screenshots/work_order.png" width="260" alt="Planning the route">
<img src="screenshots/fault_report.png" width="260" alt="Fault report">
</p>
