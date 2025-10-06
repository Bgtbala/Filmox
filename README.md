🎬 Filmox – Entertainment Engagement Platform

Filmox is an interactive entertainment platform built using the MERN stack, designed to engage fans through highlights, media, fanclubs, and live chats, with role-based access and real-time features.

🚀 Tech Stack

Frontend: React.js, Redux / Context API, Socket.io
Backend: Node.js, Express.js
Database: MongoDB (Aggregation Framework), Redis
Deployment: AWS EC2, Nginx, PM2
Other Tools: JWT Authentication, Mongoose, Bcrypt, Axios

⚙️ Key Features
🧩 1. Role-Based Authentication

Filmox supports three user roles, each with specific access:

Admin: Full control over users, modules, and analytics.

Sub-Admin: Assigned to specific modules (Phonebook, Fanclub, Highlights, General Media, or Chat) and can manage only those modules.

User: Can follow fanclubs, view highlights, engage with media, and use live chat.

Authentication and access control are implemented securely using JWT tokens and middleware-based role validation.

📂 2. Modules & Access

Filmox contains several modules for content and interaction:

Phonebook – Contact lists and fan directories.

Fanclub – Follow and engage with fan communities.

General Media – Posts with images, videos, and articles.

Highlights – BTS, trailers, and teasers.

Chat – Real-time messaging using sockets.

Sub-admins can be assigned to specific modules and will see only their assigned sections.

💡 3. Redis-Powered Feeds

User feeds (Phonebook, Fanclub, Media, Highlights) are cached and served using Redis, enabling fast and scalable content retrieval.

Reduces database load and ensures smoother feed updates.

💬 4. Live Chat

Implemented with Socket.io for real-time communication.

Supports one-on-one and group chats, with fast updates and presence tracking.

🧱 5. Scalable Architecture

MERN stack ensures modularity and maintainability.

Redis optimizes feed retrieval for high traffic.

Sockets handle live interactions.

Deployed on AWS EC2 with Nginx and PM2 for reliable uptime.

🧠 Highlights

✅ Role-based access with module-level sub-admin control
✅ Redis-powered feeds for ultra-fast content delivery
✅ Real-time chat using sockets
✅ Admin dashboard for managing modules and analytics
