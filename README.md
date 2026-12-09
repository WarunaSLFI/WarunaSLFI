# Hi, I'm Waruna

I'm a Software Engineering student at **TAMK** in Tampere. I build and deploy full-stack apps with TypeScript, React, Next.js, Node.js, C#/.NET and PostgreSQL — with tests, CI and a live demo on every featured project, and Azure with Terraform for IT Helpdesk.

I also have 2.5 years of part-time remote full-stack experience at **TechieLeaders**, and a BSc in Computer Science from the University of Derby.

**Looking for a paid, mostly remote full-stack internship** (or junior role), remote or in Tampere. Available now.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-warunarathnamalala-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/warunarathnamalala/)
[![Email](https://img.shields.io/badge/Email-warunaslfi@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:warunaslfi@gmail.com)
[![CV](https://img.shields.io/badge/CV-Download-555555?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://github.com/WarunaSLFI/WarunaSLFI/blob/main/Waruna_Bandara_Rathnamalala_Software_Engineering_Intern_TAMK.pdf)

## Featured work

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>🎫 <a href="https://github.com/WarunaSLFI/it-helpdesk">IT Helpdesk</a></h3>
      <a href="https://it-helpdesk-production-f4fedb16.up.railway.app"><img src="https://raw.githubusercontent.com/WarunaSLFI/it-helpdesk/main/docs/screenshots/reports.webp" alt="IT Helpdesk reports page with created vs resolved chart, SLA by priority and agent workload" width="100%" /></a>
      <p>Ticket system with user, agent and admin roles and SLA deadlines. Live updates over SignalR and a reports page with hand-built SVG charts. Ticket emails go through a transactional outbox and Azure Service Bus, so none are lost if the app crashes. Runs on Azure Container Apps, set up with Terraform and deployed by GitHub Actions with OIDC (no stored keys). 88 xUnit tests and Playwright end-to-end tests in CI.</p>
      <p><a href="https://it-helpdesk-production-f4fedb16.up.railway.app"><strong>Live demo</strong></a> · <a href="https://ca-helpdesk.wittytree-a816fb6f.polandcentral.azurecontainerapps.io"><strong>On Azure</strong></a> · <a href="https://it-helpdesk-production-f4fedb16.up.railway.app/docs"><strong>API docs</strong></a> · <a href="https://github.com/WarunaSLFI/it-helpdesk"><strong>Code</strong></a><br />
      C# · ASP.NET Core · Angular · PostgreSQL · Azure · Terraform</p>
    </td>
    <td valign="top" width="50%">
      <h3>💈 <a href="https://github.com/WarunaSLFI/barbershop-booking">Barbershop Booking</a></h3>
      <a href="https://barbershop-booking-production-3d5d07fc.up.railway.app/"><img src="https://raw.githubusercontent.com/WarunaSLFI/barbershop-booking/main/docs/screenshots/owner-dashboard.webp" alt="Owner dashboard for Barbershop Booking, showing booked and available slots" width="100%" /></a>
      <p>Booking app where double-booking is impossible — a row lock and a unique index, proven by a concurrency test and by two real browsers racing for the same slot. The demo's owner dashboard runs on the real API, on its own database schema that resets daily. Playwright and axe accessibility checks in CI.</p>
      <p><a href="https://barbershop-booking-production-3d5d07fc.up.railway.app/"><strong>Live demo</strong></a> · <a href="https://github.com/WarunaSLFI/barbershop-booking"><strong>Code</strong></a><br />
      React · TypeScript · Express · PostgreSQL</p>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>🛵 <a href="https://github.com/WarunaSLFI/courier-pay-tracker">Courier Pay Tracker</a></h3>
      <a href="https://courier-pay-tracker-production.up.railway.app"><img src="https://raw.githubusercontent.com/WarunaSLFI/courier-pay-tracker/main/docs/screenshots/dashboard.png" alt="Courier Pay Tracker dashboard with hours against the 30 h and 1,560 h limits, pay this week and this year, and € per hour" width="100%" /></a>
      <p>For student couriers: log shifts with their pay, see the real € per hour before and after work costs, and stay under the 30 h / 1,560 h limits. One-click demo account with four months of sample data, CSV export. Unit tests, plus Playwright and axe accessibility tests on desktop and mobile in CI.</p>
      <p><a href="https://courier-pay-tracker-production.up.railway.app"><strong>Live demo</strong></a> · <a href="https://github.com/WarunaSLFI/courier-pay-tracker"><strong>Code</strong></a><br />
      Next.js · TypeScript · Prisma · PostgreSQL</p>
    </td>
    <td valign="top" width="50%">
      <h3>⏱️ <a href="https://github.com/WarunaSLFI/time-tracker-fullstack">Time Tracker</a></h3>
      <a href="https://time-tracker-fullstack-production.up.railway.app"><img src="https://raw.githubusercontent.com/WarunaSLFI/time-tracker-fullstack/main/docs/screenshots/tasks.png" alt="Time Tracker tasks view, with tags and running timers" width="100%" /></a>
      <p>Tasks, tags and timers. Strict TypeScript client, tags in a join table with versioned SQL migrations, 46 API tests and 55 client tests, Docker and CI.</p>
      <p><a href="https://time-tracker-fullstack-production.up.railway.app"><strong>Live demo</strong></a> · <a href="https://github.com/WarunaSLFI/time-tracker-fullstack"><strong>Code</strong></a><br />
      React · TypeScript · Express · PostgreSQL</p>
    </td>
  </tr>
</table>

**More projects:** [Study Planner SaaS](https://study-planner-saas.vercel.app) ([code](https://github.com/WarunaSLFI/study-planner-saas)) · [RPS Analytics Dashboard](https://github.com/WarunaSLFI/rps-analytics-dashboard) (104 Jest tests) · [SalonPilot SaaS](https://github.com/WarunaSLFI/salonpilot-saas) · [CodeLens](https://github.com/WarunaSLFI/codelens) (AI code reviewer) · [Nimbus Weather](https://github.com/WarunaSLFI/nimbus-weather)

## Tech stack

**Frontend**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)

**Backend and data**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

**Quality, cloud and delivery**

![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

English (fluent) · Finnish (A2) · Sinhala (native)

Comfortable with AI-assisted development (Claude Code, OpenAI Codex, Gemini CLI). I still design the architecture and write the tests.
