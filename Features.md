# Project mail-server-dev Features

## Existing Features

### Backend (server/)
- Mail reception: stores received mails in a mails.db database (probably SQLite).
- API to access mails: allows the frontend to display the list and details of mails (to be confirmed).
- Dockerization: ability to run the server in a container.

### Frontend (web/)
- Display of the mail list.
- Display of mail details.
- Home page.
- Error handling (404).
- Reusable layouts: header, sidebar, container, theme-dropdown.
- Theming: theme management (theme-store, theme-dropdown).

---

## Features to Consider / Missing

### Backend
- Sending mails (SMTP out): ability to simulate sending mails from the interface.
- Mail deletion: API to delete one or more mails.
- Search/filtering: API to search mails by sender, subject, date, etc.
- Email download: ability to download a mail in .eml format.
- Attachments: management and display of attachments.
- Multi-user: management of several mailboxes or users.
- Database reset: endpoint to reset the mail database (useful in dev).
- Webhooks/notifications: notify the frontend in real time when a mail is received (WebSocket, SSE, etc.).
- Authentication: simulate user sessions even in dev.

### Frontend
- Mail search/filtering: search bar, filters by date, sender, etc.
- Mail deletion: button to delete a mail or empty the inbox.
- Attachment display: viewing and downloading.
- Raw headers display: view the mail "source" (useful for debugging).
- Sending mails: form to send a test mail.
- Real-time notifications: instant display of newly received mails.
- Pagination or lazy loading: for inboxes with many mails.
- Multi-user management: switch between different mailboxes.
- Dark/light mode: check if complete.
- Accessibility and responsiveness: ensure the UI is usable on mobile and accessible.

---

## Bonus Features Useful in Dev
- Mail import/export: to test with real datasets.
- Detailed logs: display server logs in the UI.
- SMTP error simulation: to test client robustness.
- Integrated API documentation: Swagger or Redoc to test endpoints.
- Integration with external clients: instructions to connect Thunderbird, Outlook, etc. to the dev server.

---

## Questions to Refine Needs
- Do you want to simulate sending mails or just receiving?
- Should multiple users/mailboxes be managed?
- Do you need real-time notifications?
- Are attachments important for your tests?
- Do you want fine-grained user/rights management, or is it open bar in dev? 