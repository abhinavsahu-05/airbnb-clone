# Airbnb Clone

A full-stack, Airbnb-inspired web application where users can explore properties, create their own listings and book stays.

**Live Demo:** [airbnb-frontend-1300.onrender.com](https://airbnb-frontend-1300.onrender.com/)

> The app is hosted on Render's free tier, so the first load may take 30-50 seconds if the server was idle.

## Features

- User signup and login with JWT authentication
- Browse available properties
- Search properties by city, title and landmark
- View individual property details
- Book a property by selecting check-in and check-out dates
- Rate properties
- Create, edit and delete your own listings
- Upload property images
- Manage user profile and personal listings
- Responsive design for different screen sizes

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React.js, React Router, Tailwind CSS, Context API, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT, Cookie Parser |
| Image Upload | Multer, Cloudinary |
| Deployment | Render |

## Getting Started

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   cd <project-folder>
   ```

2. Install dependencies for the backend and the frontend:

   ```bash
   cd backend
   npm install
   cd ../frontend
   npm install
   ```

3. Create a `.env` file in the backend folder:

   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```

4. Start the backend and the frontend (in two terminals):

   ```bash
   cd backend
   npm run dev
   ```

   ```bash
   cd frontend
   npm run dev
   ```

## Future Improvements

- Reviews with comments
- Payment integration
- Wishlist for saved properties
