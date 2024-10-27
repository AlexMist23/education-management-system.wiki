# Frontend Architecture

## Page Organization

```plaintext
/app/admin/users/
├── page.tsx                    # Main list page
├── loading.tsx                 # Loading state
├── error.tsx                   # Error handling
├── new/                        # User creation
└── [id]/                       # User details/edit
```

## Component Structure

```plaintext
/app/admin/users/_components/
├── user-table/                 # TanStack Table implementations
│   ├── columns.tsx             # Column definitions
│   ├── filters.tsx             # Filter components
│   └── table.tsx               # Table implementation
├── user-operations/           # Action components
├── user-dialogs/              # Modal components
└── forms/                    # Form components
```

## Key Components

1. List Components

1. data-table with sortable columns
2. Pagination controls
3. Bulk action handlers



2. Operation Components

1. DeleteDialog: Confirmation UI
2. StatusToggle: Quick actions
3. QuickEditDialog: Inline editing
4. QuickViewDialog: Detail preview



3. Form Components

1. UserForm: Reusable form logic
2. Custom form fields
3. Validation schemas