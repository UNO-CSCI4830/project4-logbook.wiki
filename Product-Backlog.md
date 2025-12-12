From highest priority to lowest:

1. Implement password hashing (BCrypt), move JWT secret to environment variables, add server-side authorization checks.
2. Implement a “register new user” flow on the login page for new users.
3. File upload to allow users to upload manuals, receipts, and warranty documents for each appliance.
4. Maintenance history timeline to provide chronological view of completed maintenance and upcoming tasks.
5. Advanced filtering to filter appliances by brand, and warranty status.
6. Alert suggestions to provide recommendations for maintenance schedules based on appliance type/industry standards.
7. Implement refresh tokens to avoid forced re-login after 1 hour.
8. Deploy `/trigger-alerts` API endpoint to production for testing.
9. Color-coded status indicators for visual status badges for warranty expiration and maintenance urgency.
10. Export functionality to allow users to export appliance inventory and maintenance history to CSV/PDF.
11. Text message notifications as an alternative to email notifications.
12. Support for sharing appliance data among household members/ tiered user access to the same account.
13. Mobile app for on-the-go access.
14. Migrate from SQLite to PostgreSQL for production scalability.
15. System-wide analytics and user management for administrators.
16. Dark mode UI theme toggle.
17. Expand category range to include custom, user created categories
18. Expand the target user audience to include businesses. 
