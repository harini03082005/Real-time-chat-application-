1. Install Node.js (LTS), Git, and MongoDB (or create MongoDB Atlas).


2. (Optional) Install Redis if the app needs it.


3. Clone or download the project repository to your machine.


4. Open the project folder in your code editor (e.g., VS Code).


5. Locate the backend (server) folder.


6. Create the environment file for backend and add required variables (PORT, MONGO_URI, JWT_SECRET, CLIENT_URL, REDIS_URL if used).


7. Install backend dependencies.


8. Ensure MongoDB (or Atlas) is running and accessible.


9. Start the backend server.


10. Open the frontend (client) folder.


11. Create frontend environment config (API base URL pointing to backend) if required.


12. Install frontend dependencies.


13. Start the frontend development server.


14. Open the app in your browser (frontend URL shown).


15. Register a new user account (signup).


16. Log in with that account and confirm you reach the dashboard.


17. Open a second browser window or incognito and create/login a second user.


18. From both windows, create or join the same chat room.


19. Send messages from one user and verify they appear instantly for the other user.


20. Test file/image upload inside chat (if available) and verify download.


21. Test typing indicator and read receipts (if implemented).


22. Test message history loading by scrolling.


23. Test logout and ensure session ends.


24. (Optional) Login as admin and verify admin features (view users, view/delete chats/files).


25. Stop and restart backend to confirm client reconnect logic (if implemented).
