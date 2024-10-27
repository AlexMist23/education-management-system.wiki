# API Structure

## RESTful API Organization

```
/api/admin/
└── users/
  ├── route.ts             # Main users endpoint (GET, POST)
  ├── [id]/route.ts        # Single user operations (GET, PUT, DELETE)
  ├── search/route.ts      # Advanced search operations
  └── bulk/route.ts        # Bulk operations
```

## Core API Endpoints

### Users Management

- GET `/api/admin/users` - List users with pagination
- POST `/api/admin/users` - Create new user
- GET `/api/admin/users/[id]` - Get user details
- PUT `/api/admin/users/[id]` - Update user
- DELETE `/api/admin/users/[id]` - Delete user
- POST `/api/admin/users/search` - Advanced user search
- POST `/api/admin/users/bulk` - Bulk operations


Similar structures will be implemented for other entities such as courses, attendance, grades, etc.

