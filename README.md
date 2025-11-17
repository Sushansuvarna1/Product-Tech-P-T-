# Frontend

src/
│
├── api/                     - Contains all API endpoint definitions
│
├── assets/                  - Stores static files like images, icons, and fonts
│
├── components/              - Reusable UI and logic components
│    context/                - React Context providers (e.g., Auth, Theme)
│    layout/                 - Common layout components (Navbar, Sidebar, Footer)
│        pages/              - Page-specific components
│        <PageName>/         - Each page in its own folder (with its CSS and JSX files)
│
├── routes/                  - Application routing configurations and protected routes
│
├── services/                - API client utilities for reusability across modules
│      api/                  - API wrappers and request logic
│
├── stateManagement/         - Centralized state management using Redux Toolkit
│    stores/                 - Redux store configuration
│    slices/                 - Slices for managing state, reducers, and API logic
│
├── utils/                   - Helper and utility functions (if required)
│
├── App.jsx                  - Root component that defines the app structure
│
└── main.jsx                 - Application entry point (ReactDOM render)


# Backend

App/
│
├── controllers/             - Contains all business logic for 
                                    handling requests and responses
│    <FeatureName>Controller.js
│
├── middlewares/             - token verification                    
│    authMiddleware.js
│
├── models/                  - Database models and schema definitions
│    <ModelName>.js
│
├── assets/                  - Static files such as images or uploads
│
├── config/                  - Application and environment configuration files
│    routes/                 - API route definitions and route-level configurations
│    database/               - Database connection and setup (e.g., MongoDB, MySQL)
│
└── utils/                   - Utility and helper functions used across the backend



