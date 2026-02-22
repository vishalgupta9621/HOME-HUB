🏠 Home-HUB

A Modern Hotel & Room Booking Web Application

Home-HUB is a full-stack hotel booking web application that allows users to explore rooms, filter by room type, check availability, and book rooms seamlessly. The application provides a smooth user experience with a responsive frontend and a robust backend architecture.

🚀 Tech Stack
🖥 Frontend

React.js

Axios

React Router

Bootstrap / CSS

Responsive UI

⚙ Backend

Spring Boot

Spring Data JPA

REST APIs

Maven

🗄 Database

PostgreSQL

☁ Cloud Storage

Cloudinary (for image upload & storage)

✨ Features

🔍 Search rooms by:

Check-in date

Check-out date

Room type

🏨 View detailed room information

💰 Dynamic pricing per night

👨‍👩‍👧 Booking with Adults & Children selection

📸 Image storage using Cloudinary

🗃 PostgreSQL database integration

🔄 RESTful API communication

📱 Fully responsive design

📂 Project Structure
Home-HUB
│
├── frontend (ReactJS)
│   ├── components
│   ├── pages
│   ├── services (API calls)
│   └── App.js
│
├── backend (Spring Boot)
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   └── config
│
└── database (PostgreSQL)
🖼 Screens Overview
🔎 Room Search Page

Filter by dates & room type

Displays available rooms

🛏 Room Listing Page

Room image

Price per night

Description

View / Book Now button

📝 Booking Page

Select check-in / check-out

Adults & Children selection

Confirm Booking

⚙ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/home-hub.git
cd home-hub
🗄 Backend Setup (Spring Boot)
Configure PostgreSQL in application.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/homehub
spring.datasource.username=your_username
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
Run Backend
mvn spring-boot:run

Backend runs at:
http://localhost:8080
🌐 Frontend Setup (ReactJS)

Navigate to frontend folder:
cd frontend
npm install
npm start

Frontend runs at:
http://localhost:3000
☁ Cloudinary Configuration

Add Cloudinary credentials in backend:
cloudinary.cloud-name=your_cloud_name
cloudinary.api-key=your_api_key
cloudinary.api-secret=your_api_secret

Used for:
Uploading room images
Secure image hosting
Fast CDN delivery
