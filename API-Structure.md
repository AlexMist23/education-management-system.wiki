# API Structure

## RESTful API Organization

```
/api/admin/
└── users/
  ├── route.ts             # Main users endpoint (GET, POST)
  ├── [id]/route.ts        # Single user operations (GET, PUT, DELETE)
  ├── search/route.ts      # Advanced search operations
  └── bulk/route.ts        # Bulk operations