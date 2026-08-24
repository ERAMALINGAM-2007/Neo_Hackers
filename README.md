# 🌍 GlobeTrotter — AI-Powered Trip Planner

GlobeTrotter is a full-stack AI-powered travel planning application that helps users create, manage, and organize their trips. The application combines a modern React frontend, a Node.js/Express backend, Supabase authentication and database services, and Google's Gemini AI to generate personalized travel suggestions and detailed itineraries.

The application allows users to create trips, manage destinations and activities, track their activity-based budget, and use AI to generate travel recommendations based on their destination, interests, duration, and budget.

---

## 📌 Problem Statement

Planning a trip manually often requires users to search across multiple sources for destinations, activities, travel suggestions, estimated costs, and day-by-day schedules.

GlobeTrotter addresses this problem by providing a centralized travel planning platform where users can:

* Create and manage trips
* Organize trips using stops and activities
* Track activity-related expenses
* Generate AI-powered activity suggestions
* Generate detailed AI-powered travel itineraries
* View and manage their trips from a single application
* Share trips through the application's sharing functionality

---

## ✨ Features

### 🔐 User Authentication

* User registration
* User login
* Supabase Authentication
* Session management
* Authenticated API requests
* Protected backend routes

### 🧳 Trip Management

Users can:

* Create trips
* View their trips
* View individual trip details
* Edit trip information
* Delete trips
* Add stops/destinations
* Update stops
* Delete stops

### 📍 Activity Management

Users can:

* Add activities to trip stops
* Update activities
* Delete activities
* Specify activity categories
* Add estimated costs
* Organize activities under trip stops

### 💰 Budget Tracking

The application provides activity-based budget tracking.

It calculates:

* Total activity expenditure
* Remaining budget
* Category-wise expenditure

For example:

```text
Trip Budget       : ₹20,000
Activity Expenses : ₹8,500
Remaining Budget  : ₹11,500
```

> Currently, the budget calculation is primarily based on activity costs stored in the application.

### 🤖 AI-Powered Activity Suggestions

The application integrates **Google Gemini** to generate travel activity suggestions based on information such as:

* Destination
* User interests
* Trip duration

The AI returns structured suggestions containing information such as:

* Activity title
* Category
* Estimated cost
* Description

Users can then add selected AI-generated activities to their trips.

### 🗺️ AI-Generated Trip Itinerary

Users can provide:

* Destination
* Trip duration
* Interests
* Budget

The Gemini model generates a structured itinerary containing information such as:

* Trip overview
* Recommended time to visit
* Estimated budget
* Daily itinerary
* Places to visit
* Travel tips
* Local cuisine
* Transportation suggestions

### 🔗 Trip Sharing

The application includes functionality for sharing trips through a public trip endpoint.

> The sharing functionality is intended to allow trip information to be accessed without requiring the same authenticated session.

---

# 🏗️ System Architecture

```text
                         USER
                           │
                           ▼
                  React + TypeScript
                      Frontend
                           │
                    Axios Requests
                           │
                           ▼
                  Node.js + Express
                       Backend
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
      Authentication                 AI Services
        Middleware                       │
             │                           ▼
             ▼                    Google Gemini
         Supabase                       AI
             │
             ▼
      PostgreSQL Database
```

---

# 🔄 Application Workflow

## 1. Authentication Flow

```text
User
  │
  ▼
Login / Signup
  │
  ▼
Supabase Authentication
  │
  ▼
Authentication Session
  │
  ▼
Access Token
  │
  ▼
React Auth Context
```

The frontend uses Supabase Authentication for user registration, login, and session management.

---

## 2. API Authentication Flow

```text
React Frontend
      │
      ▼
Axios Request
      │
      ▼
Axios Interceptor
      │
      ▼
Get Supabase Access Token
      │
      ▼
Authorization: Bearer <token>
      │
      ▼
Express Backend
      │
      ▼
Authentication Middleware
      │
      ▼
Verify User
      │
      ▼
Controller
```

The Axios interceptor automatically attaches the current authentication token to API requests.

---

## 3. Trip Creation Flow

```text
Create Trip Form
       │
       ▼
React Frontend
       │
       ▼
POST /api/trips
       │
       ▼
Authentication Middleware
       │
       ▼
Trip Controller
       │
       ▼
Supabase Database
       │
       ▼
Trip Created
```

---

## 4. AI Activity Suggestion Flow

```text
User Input
   │
   ├── Destination
   ├── Interests
   └── Duration
          │
          ▼
React Frontend
          │
          ▼
POST /api/ai/suggest
          │
          ▼
Express Backend
          │
          ▼
AI Controller
          │
          ▼
Google Gemini
          │
          ▼
Structured JSON Response
          │
          ▼
Backend Validation
          │
          ▼
Frontend
          │
          ▼
Display Suggestions
```

---

## 5. AI Trip Plan Flow

```text
Destination
Duration
Interests
Budget
    │
    ▼
React Frontend
    │
    ▼
POST /api/ai/trip-plan
    │
    ▼
Express Backend
    │
    ▼
Gemini API
    │
    ▼
Generated JSON
    │
    ▼
JSON Parsing & Validation
    │
    ▼
Frontend
    │
    ▼
Detailed Itinerary
```

---

# 🛠️ Technology Stack

## Frontend

| Technology           | Purpose                             |
| -------------------- | ----------------------------------- |
| React                | Building the user interface         |
| TypeScript           | Type-safe JavaScript development    |
| Vite                 | Frontend development and build tool |
| Tailwind CSS         | Styling                             |
| React Router         | Client-side routing                 |
| Axios                | HTTP/API communication              |
| TanStack React Query | Server-state management and caching |
| Framer Motion        | UI animations                       |
| Lucide React         | Icons                               |
| Radix UI             | Accessible UI primitives            |
| Sonner               | Toast notifications                 |
| date-fns             | Date manipulation                   |

## Backend

| Technology               | Purpose                                   |
| ------------------------ | ----------------------------------------- |
| Node.js                  | Backend runtime                           |
| Express.js               | REST API framework                        |
| CORS                     | Cross-origin request handling             |
| Supabase JS              | Authentication and database communication |
| Google Generative AI SDK | Gemini AI integration                     |

## Database & Authentication

| Technology         | Purpose                       |
| ------------------ | ----------------------------- |
| Supabase           | Backend-as-a-Service          |
| PostgreSQL         | Relational database           |
| Supabase Auth      | User authentication           |
| Row Level Security | Database-level access control |

## AI

| Technology       | Purpose                                         |
| ---------------- | ----------------------------------------------- |
| Google Gemini    | AI-generated travel suggestions and itineraries |
| Gemini 2.5 Flash | Generative AI model used by the backend         |

---

# 📂 Project Structure

```text
GlobeTrotter/
│
├── backend/
│   │
│   ├── config/
│   │   ├── db.js
│   │   └── supabaseHelper.js
│   │
│   ├── controllers/
│   │   ├── aiController.js
│   │   ├── tripController.js
│   │   └── userController.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── routes/
│   │   ├── aiRoutes.js
│   │   ├── tripRoutes.js
│   │   └── userRoutes.js
│   │
│   └── server.js
│
├── src/
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── TripCard.tsx
│   │   ├── DestinationCard.tsx
│   │   ├── CreateTripDialog.tsx
│   │   └── EditTripDialog.tsx
│   │
│   ├── context/
│   │   └── AuthContext.tsx
│   │
│   ├── hooks/
│   │   ├── use-mobile.tsx
│   │   └── use-toast.ts
│   │
│   ├── lib/
│   │   ├── api.ts
│   │   ├── supabase.ts
│   │   └── utils.ts
│   │
│   ├── pages/
│   │   ├── Index.tsx
│   │   ├── Login.tsx
│   │   ├── Signup.tsx
│   │   ├── MyTrips.tsx
│   │   ├── CreateTrip.tsx
│   │   ├── TripDetail.tsx
│   │   ├── Explore.tsx
│   │   └── NotFound.tsx
│   │
│   ├── App.tsx
│   └── main.tsx
│
├── public/
│
├── package.json
├── vite.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

---

# 🗄️ Database Structure

The application uses Supabase/PostgreSQL for persistent data.

The primary entities are:

```text
User
 │
 └── Trips
       │
       ├── Stops
       │     │
       │     └── Activities
       │
       └── Activities
```

### Main entities

#### Profiles

Stores application-level user information.

#### Trips

Stores information such as:

* Trip title
* Start date
* End date
* Budget
* Currency
* User ownership
* Sharing information

#### Stops

Represents destinations/stops associated with a trip.

#### Activities

Represents activities associated with stops/trips.

Activity information includes:

* Title
* Description
* Category
* Cost
* Related trip/stop

---

# 🔌 API Structure

The backend exposes REST API endpoints grouped into three major areas.

## User APIs

```text
/api/users
```

Used for user-related operations.

## Trip APIs

```text
/api/trips
```

Used for:

* Creating trips
* Getting trips
* Getting trip details
* Updating trips
* Deleting trips
* Managing stops
* Managing activities
* Budget calculations
* Trip sharing

## AI APIs

```text
/api/ai
```

### Activity Suggestions

```text
POST /api/ai/suggest
```

Generates AI-powered activity suggestions.

### Trip Plan

```text
POST /api/ai/trip-plan
```

Generates a detailed AI-powered itinerary.

---

# 🤖 AI Response Processing

Because generative AI can sometimes return additional formatting around JSON, the backend processes the Gemini response before sending it to the frontend.

The general process is:

```text
Gemini Response
      │
      ▼
Trim Response
      │
      ▼
Remove Markdown Formatting
      │
      ▼
Extract JSON
      │
      ▼
JSON.parse()
      │
      ▼
Validate Structure
      │
      ▼
Return JSON to Frontend
```

If the generated response cannot be parsed correctly, the backend returns an appropriate error instead of sending malformed data to the frontend.

---

# ⚡ Performance Considerations

The application uses several techniques to improve frontend performance and user experience.

### React Query

TanStack React Query is used for server-side data management, caching, refetching, loading states, and error handling.

### Parallel AI Requests

The Explore page can request AI activity suggestions and a detailed trip plan concurrently using `Promise.all()`.

```text
AI Activity Suggestions ───┐
                           ├── Promise.all()
AI Trip Plan ──────────────┘
```

### AI Request Timeout

The frontend uses `AbortController` to prevent AI requests from remaining pending indefinitely.

---

# 🔐 Security

The application uses several security mechanisms:

* Supabase Authentication
* Bearer token authentication
* Backend authentication middleware
* Environment variables for API configuration
* Authenticated database access
* User-specific data access

### Environment Variables

Sensitive configuration should be stored in environment variables.

Example:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_URL=http://localhost:5000/api
```

Backend:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_service_key
GEMINI_API_KEY=your_gemini_api_key
PORT=5000
```

> Never commit actual API keys, service keys, passwords, or other secrets to GitHub.

---

# 🚀 Installation

## Prerequisites

Install:

* Node.js
* npm
* A Supabase project
* A Google Gemini API key

---

## 1. Clone the Repository

```bash
git clone <your-repository-url>
cd GlobeTrotter
```

---

## 2. Install Frontend Dependencies

```bash
npm install
```

---

## 3. Install Backend Dependencies

```bash
cd backend
npm install
cd ..
```

---

## 4. Configure Environment Variables

Create the required `.env` files and add your Supabase and Gemini configuration.

Do not commit `.env` files containing real credentials.

---

# ▶️ Running the Application

## Start the Backend

From the backend directory:

```bash
node server.js
```

The backend runs on the configured port, typically:

```text
http://localhost:5000
```

---

## Start the Frontend

From the project root:

```bash
npm run dev
```

The Vite development server will provide the frontend URL in the terminal.

---

# 🧪 Error Handling

The application handles several common failures.

### Authentication errors

Unauthorized requests return:

```text
401 Unauthorized
```

### AI errors

The backend handles cases such as:

* Invalid Gemini responses
* Invalid JSON
* Gemini API errors
* API quota/rate-limit errors

### Frontend errors

The frontend displays appropriate notifications for:

* API failures
* Authentication failures
* AI generation failures
* Timeouts
* Invalid responses

---

# ⚠️ Current Limitations

The current implementation has several limitations that can be addressed in future versions.

### AI-generated information

Travel recommendations and costs generated by Gemini are estimates and should not be considered real-time verified information.

The current implementation does not directly connect Gemini to:

* Live flight pricing
* Hotel booking systems
* Real-time transportation APIs
* Real-time weather APIs
* Google Maps or other live mapping services

### Budget calculation

The current budget calculation primarily considers activity costs stored in the application. It does not automatically retrieve real-world hotel, flight, food, or transportation prices.

### Input validation

Additional backend-side schema validation can be added to make the API more robust against invalid input.

### AI API usage

AI endpoints can be further protected with:

* Rate limiting
* Request quotas
* Input-size restrictions
* Usage monitoring

### Sharing

The trip-sharing functionality can be further improved with dedicated public sharing routes and a dedicated public trip-view page.

---

# 🔮 Future Improvements

Potential improvements include:

* 🗺️ Interactive maps and route visualization
* ✈️ Real-time flight information
* 🏨 Hotel and accommodation APIs
* 🌦️ Weather integration
* 🚆 Transportation APIs
* 💰 Real-time travel price estimation
* 🔎 Location search and geocoding
* 📱 Progressive Web App improvements
* 🔔 Trip reminders and notifications
* 📊 Advanced expense analytics
* 🧠 Retrieval-Augmented Generation (RAG) using trusted travel data
* 🔐 More advanced role-based access control
* 🛡️ API rate limiting
* ✅ Stronger backend schema validation
* ⚡ AI response caching
* 📈 Scalable background processing for AI requests

---

# 🧠 Generative AI vs RAG

The current application uses **Generative AI through Gemini**.

The current architecture is:

```text
User Input
    ↓
Prompt
    ↓
Gemini
    ↓
Generated Response
```

It does **not currently implement Retrieval-Augmented Generation (RAG)**.

A future RAG implementation could use:

```text
Trusted Travel Data
       ↓
Document Processing
       ↓
Embeddings
       ↓
Vector Database
       ↓
Retriever
       ↓
Relevant Travel Information
       ↓
Gemini
       ↓
Grounded Travel Recommendation
```

This could help reduce hallucinations and provide more reliable travel information.

---

# 📈 Scalability Improvements

For a larger production deployment, the architecture could be extended to:

```text
                    Load Balancer
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
          Backend     Backend     Backend
          Server 1    Server 2    Server 3
             │           │           │
             └───────────┼───────────┘
                         │
                    Supabase
                         │
                    PostgreSQL
                         
AI Requests
    │
    ▼
Message Queue
    │
    ▼
AI Workers
    │
    ▼
Gemini API
```

Caching, rate limiting, background processing, and monitoring could also be introduced.

---

# 📊 Project Highlights

| Area              | Implementation           |
| ----------------- | ------------------------ |
| Frontend          | React + TypeScript       |
| Backend           | Node.js + Express        |
| Authentication    | Supabase Auth            |
| Database          | PostgreSQL via Supabase  |
| AI                | Google Gemini            |
| API Communication | Axios                    |
| State Management  | TanStack React Query     |
| Styling           | Tailwind CSS             |
| Routing           | React Router             |
| AI Output         | Structured JSON          |
| Budget Tracking   | Activity-based           |
| Architecture      | Full-stack client-server |

---

# 🎯 Learning Outcomes

This project provided practical experience in:

* Full-stack web application development
* React and TypeScript
* REST API development
* Node.js and Express
* Authentication and authorization
* Supabase and PostgreSQL
* API integration
* Generative AI integration
* Prompt engineering
* Structured AI output handling
* JSON parsing and validation
* Server-state management
* Error handling
* API security
* Frontend-backend communication
* Application architecture

---

# 👨‍💻 Project Summary

**GlobeTrotter** demonstrates how a modern full-stack web application can integrate Generative AI into a practical travel-planning workflow.

The application combines:

```text
React + TypeScript
        +
Node.js + Express
        +
Supabase + PostgreSQL
        +
Google Gemini
```

to provide users with a centralized platform for creating trips, organizing destinations and activities, tracking activity-based expenses, and generating personalized AI-powered travel recommendations.

---

## 📄 License

This project is intended for educational and demonstration purposes.
