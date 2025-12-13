# Sweet Shop Management System

## Project Overview

This is a comprehensive full-stack Sweet Shop Management System built as part of a Test-Driven Development (TDD) kata. The application demonstrates proficiency in modern web development practices, including RESTful API design, database management, frontend development, automated testing, and AI-assisted development workflows.

The system enables users to browse and purchase sweets while providing administrators with tools to manage inventory through an intuitive interface.

---

## Technology Stack

### Backend
- **Runtime:** Node.js with Express.js
- **Language:** TypeScript
- **Database:** PostgreSQL
- **ORM:** Prisma/TypeORM/Sequelize
- **Authentication:** JWT (JSON Web Tokens)
- **Testing:** Jest + Supertest

### Frontend
- **Framework:** React.js with Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS / Material UI
- **Build Tool:** Vite

---

## Features

### User Features
- **Authentication:** Secure user registration and login system
- **Browse Sweets:** View all available sweets with detailed information
- **Search & Filter:** Find sweets by name, category, or price range
- **Purchase:** Buy sweets with real-time inventory updates
- **Responsive Design:** Seamless experience across desktop and mobile devices

### Admin Features
- **Inventory Management:** Add, update, and delete sweets from the catalog
- **Stock Control:** Restock items to maintain inventory levels
- **Protected Routes:** Admin-only access to management features

---

## API Endpoints

### Authentication
- `POST /api/auth/register` — Create a new user account
- `POST /api/auth/login` — Authenticate and receive JWT token

### Sweets Management
- `GET /api/sweets` — Retrieve all available sweets
- `GET /api/sweets/search` — Search sweets by name, category, or price
- `POST /api/sweets` — Add a new sweet (Admin only)
- `PUT /api/sweets/:id` — Update sweet details (Admin only)
- `DELETE /api/sweets/:id` — Remove a sweet from inventory (Admin only)

### Inventory Operations
- `POST /api/sweets/:id/purchase` — Purchase a sweet (decreases quantity)
- `POST /api/sweets/:id/restock` — Restock inventory (Admin only)

### Data Model
Each sweet contains:
- **ID:** Unique identifier
- **Name:** Sweet name
- **Category:** Classification (e.g., chocolate, candy, pastry)
- **Price:** Cost per unit
- **Quantity:** Available stock

---

## Application Screenshots

<img width="1865" height="831" alt="Screenshot 2025-09-27 150306" src="https://github.com/user-attachments/assets/29c924a8-57bc-4651-b6da-642bb4456ddc" />
<img width="1901" height="849" alt="Screenshot 2025-09-27 150321" src="https://github.com/user-attachments/assets/b5a8b994-b51a-4702-b61b-40e57275c32b" />
<img width="1885" height="852" alt="Screenshot 2025-09-27 150328" src="https://github.com/user-attachments/assets/79a3e2c1-f1ae-40f7-8d1f-ff4984ccb3a4" />
<img width="1863" height="845" alt="Screenshot 2025-09-27 150351" src="https://github.com/user-attachments/assets/ffdde8ea-18d7-41a0-8557-b679932679d6" />
<img width="1844" height="861" alt="Screenshot 2025-09-27 150315" src="https://github.com/user-attachments/assets/49eb90d1-248a-4703-80ed-8b34db60f635" />

---

## Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL (v13 or higher)
- npm or yarn package manager

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the `/backend` directory with the following configuration:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/sweetshop
JWT_SECRET=your_secret_key_here
PORT=5000
```

4. Run database migrations:
```bash
npx prisma migrate dev
```

5. Start the development server:
```bash
npm run dev
```

The backend API will be available at `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the `/frontend` directory:
```env
VITE_API_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm run dev
```

The frontend application will be available at `http://localhost:5173` (or the port shown in your terminal)

---

## Testing

### Running Backend Tests

The backend includes comprehensive test coverage using Jest and Supertest:
```bash
cd backend
npm run test
```

### Test Coverage

Tests cover:
- Authentication endpoints (registration, login)
- CRUD operations for sweets management
- Purchase and restock functionality
- Authorization and access control
- Input validation and error handling

The project follows Test-Driven Development (TDD) principles with a clear Red-Green-Refactor pattern visible in the commit history.

---

## Development Approach

### Test-Driven Development (TDD)

This project was built following strict TDD principles:
- Tests were written before implementing features
- Commit history demonstrates the Red-Green-Refactor cycle
- High test coverage ensures code reliability and maintainability

### Clean Code Practices

The codebase adheres to:
- SOLID principles for maintainable architecture
- Clear naming conventions and meaningful variable names
- Comprehensive code documentation
- Consistent code formatting and style
- Separation of concerns across layers (routes, controllers, services, models)

### Version Control

Git was used throughout development with:
- Frequent, atomic commits
- Descriptive commit messages that tell the development story
- Feature branches for major functionality
- Co-authorship attribution for AI-assisted code

---

## My AI Usage

### Tools Used

**GitHub Copilot**
- Generated initial boilerplate code for controllers and services
- Assisted with writing repetitive CRUD operations
- Provided suggestions for TypeScript type definitions
- Helped create test case structures

**ChatGPT**
- Brainstormed API endpoint architecture and RESTful design patterns
- Assisted in writing clear and comprehensive README documentation
- Helped debug complex test failures and async/await issues
- Provided guidance on error handling best practices

**Gemini**
- Offered suggestions for API documentation structure
- Assisted in refining search functionality implementation
- Provided insights on database query optimization

### How AI Impacted My Workflow

AI tools significantly enhanced my development productivity by:

1. **Reducing Boilerplate Time:** AI generated repetitive code structures, allowing me to focus on business logic and unique features.

2. **Accelerating Problem-Solving:** When encountering bugs or test failures, AI provided quick debugging suggestions and alternative approaches.

3. **Improving Code Quality:** AI suggestions often highlighted edge cases and error scenarios I hadn't initially considered.

4. **Learning Catalyst:** AI explanations helped me understand patterns and best practices more quickly than traditional documentation alone.

### Reflection

While AI tools were invaluable for accelerating development, all generated code was:
- Carefully reviewed and understood before integration
- Refactored to match project conventions and standards
- Thoroughly tested to ensure correctness
- Modified to fit specific business requirements

AI served as a productivity multiplier, not a replacement for understanding. The final codebase represents my own work, enhanced by modern development tools. I maintained full control over architectural decisions, ensured code quality through testing, and took responsibility for all implementations.

---

## Future Enhancements

Potential improvements for future iterations:
- Payment gateway integration for real transactions
- Order history and user purchase tracking
- Email notifications for low stock alerts
- Advanced analytics dashboard for administrators
- Mobile application using React Native
- Real-time inventory updates using WebSockets

---

## License

This project is developed as an educational assignment and is available for learning purposes.

---

## Contact

For questions or feedback regarding this project, please reach out through the repository's issue tracker.

---

**Note:** This project was developed with the assistance of AI tools as part of modern development practices. All code has been personally reviewed, tested, and validated. Plagiarism from other repositories or developers was strictly avoided, ensuring this work represents authentic skill development augmented by contemporary tooling.