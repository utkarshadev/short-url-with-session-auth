# Short URL with Session Auth

A Node.js application for shortening URLs with user authentication and session management.

## Features
- User signup and login
- Session-based authentication
- URL shortening
- Click analytics
- Responsive Bootstrap UI

## Getting Started

1. Clone the repository:
   ```sh
   git clone <your-repo-url>
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Start MongoDB locally or set your `MONGODB` environment variable.
4. Run the app:
   ```sh
   node index.js
   ```
5. Visit `http://localhost:8001` in your browser.

## Folder Structure
- `controllers/` - Route handlers
- `middlewares/` - Authentication middleware
- `models/` - Mongoose models
- `routes/` - Express routes
- `service/` - Session service
- `views/` - EJS templates

## License
MIT
