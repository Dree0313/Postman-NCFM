# Postman-NCFM
This repository contains a portion of my process for generating and serving Sunday event schedules using Postman.

Features

Automatic Sunday Generation: Generates upcoming Sundays for the next month.

Event Management: View and delete events.

Cross-Origin Requests: CORS enabled for frontend integration.

Device-Compatible: Tested to work on web.

Backend Endpoints
Method	Endpoint	Description
POST	/generate-sundays	Regenerates Sunday events for the next month.
GET	/events	Returns all stored Sunday events.
DELETE	/events/:date	Deletes a specific event by date (YYYY-MM-DD).
Usage

Testing with Postman

Regenerate Sunday Events

Method: POST

URL: [http://localhost:3000/generate-sundays](https://ncfm-backend.onrender.com/generate-sundays)

Note: The POST /generate-sundays step ensures the latest events are available before fetching them. Without this step, the GET endpoint will only return the events currently stored in memory.

Frontend Integration

The backend is fully compatible with a React frontend. Example fetch sequence:

// Generate latest Sundays, then fetch events
fetch("https://ncfm-backend.onrender.com/generate-sundays", { method: "POST" })
  .then(() => fetch(`https://ncfm-backend.onrender.com/events?ts=${Date.now()}`, { cache: "no-store" }))
  .then(res => res.json())
  .then(data => {
  console.log("Fetched events:", data);
  setEvents(data);
})

<img width="1847" height="951" alt="Screenshot 2025-12-10 185724" src="https://github.com/user-attachments/assets/d485dffa-ceaa-46a5-8e69-43dd11eb72d0" />



