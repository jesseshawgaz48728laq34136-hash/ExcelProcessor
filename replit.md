# Excel Processor - Web Application

## Overview
A web application that receives HTTP POST requests with Excel files (.xlsx, .xls), processes them, and returns structured JSON data. The application provides both a user-friendly web interface and a REST API endpoint.

## Current State
- **Status**: MVP Complete
- **Last Updated**: December 2024

## Project Architecture

### Frontend (React + TypeScript)
- **Location**: `client/src/`
- **Main Page**: `client/src/pages/home.tsx` - File upload interface with drag-and-drop, processing states, and results display
- **Routing**: Uses `wouter` for client-side routing
- **Styling**: Tailwind CSS with shadcn/ui components
- **State Management**: React useState hooks with TanStack Query available

### Backend (Express + TypeScript)
- **Location**: `server/`
- **Routes**: `server/routes.ts` - API endpoint for file upload
- **Entry**: `server/index.ts`

### Shared
- **Location**: `shared/schema.ts` - TypeScript types and Zod schemas

## API Endpoints

### POST /api/upload
Upload and process an Excel file.

**Request**:
- Content-Type: `multipart/form-data`
- Body: `file` - Excel file (.xlsx, .xls)
- Max file size: 10MB

**Response**:
```json
{
  "success": true,
  "fileName": "example.xlsx",
  "fileSize": 12345,
  "sheets": [
    {
      "name": "Sheet1",
      "rowCount": 100,
      "columnCount": 5,
      "headers": ["A", "B", "C", "D", "E"],
      "data": [
        {"A": "value1", "B": "value2", ...}
      ]
    }
  ],
  "processingTime": 45
}
```

**Error Response**:
```json
{
  "success": false,
  "fileName": "",
  "fileSize": 0,
  "sheets": [],
  "processingTime": 0,
  "error": "Error message"
}
```

## Key Dependencies
- **xlsx**: Excel file parsing
- **multer**: File upload handling
- **express**: Backend server
- **react**: Frontend framework
- **tailwindcss**: Styling
- **shadcn/ui**: UI components

## Running the Application
The application runs with `npm run dev` which starts both the Express backend and Vite frontend on port 5000.

## File Structure
```
├── client/
│   └── src/
│       ├── pages/
│       │   └── home.tsx       # Main upload page
│       ├── components/ui/     # shadcn UI components
│       └── App.tsx            # App router
├── server/
│   └── routes.ts              # API endpoints
├── shared/
│   └── schema.ts              # Type definitions
└── design_guidelines.md       # Design system documentation
```
