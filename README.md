# Todo List API - Backend

A RESTful API for managing todo tasks built with Express.js, TypeScript, Prisma, and MySQL.

## Features

- Create, read, update, and delete tasks
- Mark tasks as completed/incomplete
- Task color selection
- Automatic timestamps
- TypeScript throughout
- MySQL database with Prisma ORM

## Prerequisites

Before running this project, make sure you have:

- **Node.js** (v18 or higher)
- **MySQL** database server running
- **npm** or **yarn** package manager

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd Back-End-Express.js-API-main
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Configuration

Create a `.env` file in the root directory:

```bash
# Database Configuration
DATABASE_URL="mysql://username:password@localhost:3306/todo_db"

# Server Configuration
PORT=5000

# Optional: JWT Secret (if implementing authentication later)
JWT_SECRET=your-secret-key
```

Important: Replace `username`, `password`, and `todo_db` with your actual MySQL credentials and database name.

### 4. Database Setup

#### Create MySQL Database

```sql
CREATE DATABASE todo_db;
```

#### Run Prisma Migrations

```bash
# Generate Prisma client
npm run db:generate

# Run database migrations
npm run db:migrate
```

#### Reset Database (if needed)

```bash
npm run db:reset
```

### 5. Start the Server

#### Development Mode

```bash
npm run dev
```

The server will start on `http://localhost:5000` with hot-reload enabled.

#### Production Mode

```bash
# Build the project
npm run build

# Start production server
npm start
```

## API Endpoints

### Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/tasks` | Get all tasks |
| `POST` | `/tasks` | Create a new task |
| `PUT` | `/tasks/:id` | Update a task |
| `DELETE` | `/tasks/:id` | Delete a task |
| `GET` | `/health` | Health check |

### Request/Response Examples

#### Create Task
```bash
POST /api/tasks
Content-Type: application/json

{
  "title": "Complete project setup",
  "color": "blue"
}
```

#### Update Task
```bash
PUT /api/tasks/:id
Content-Type: application/json

{
  "title": "Updated task title",
  "completed": true,
  "color": "green"
}
```

## Database Schema

The `Task` model includes:

- `id`: Unique identifier (auto-generated)
- `title`: Task description (required)
- `color`: Task color (defaults to "blue")
- `completed`: Completion status (defaults to false)
- `createdAt`: Creation timestamp
- `updatedAt`: Last update timestamp

## Available Scripts

- `npm run dev` - Start development server with nodemon
- `npm run build` - Build TypeScript to JavaScript
- `npm start` - Start production server
- `npm run db:generate` - Generate Prisma client
- `npm run db:migrate` - Run database migrations
- `npm run db:reset` - Reset database (drops all data)

## Project Structure

```
src/
├── app.ts              # Main Express application
├── prisma.ts           # Prisma client configuration
├── routes/
│   └── taskRoutes.ts   # API route definitions
└── controllers/
    └── taskController.ts # Business logic for tasks
```

## Troubleshooting

### Common Issues

1. Database Connection Error
   - Verify MySQL server is running
   - Check DATABASE_URL in .env file
   - Ensure database exists and credentials are correct

2. Prisma Migration Issues
   - Run `npm run db:generate` first
   - Check if database schema matches Prisma schema
   - Use `npm run db:reset` to start fresh if needed

3. Port Already in Use
   - Change PORT in .env file
   - Kill process using the current port

### Error Logs

Check the console output for detailed error messages. The API includes proper error handling with meaningful error responses.

## Development

### Adding New Features

1. Update Prisma schema if needed
2. Create new controllers in `src/controllers/`
3. Add routes in `src/routes/`
4. Update this README with new endpoints

### Code Style

- Use TypeScript strict mode
- Follow Express.js best practices
- Implement proper error handling
- Use async/await for database operations

## License

ISC
