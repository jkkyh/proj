# BMI Calculator Application

## Overview

This is a professional, academic-style web-based BMI (Body Mass Index) Calculator built for Badya University. The application features a clean design with the university's blue and orange branding, allows users to calculate their BMI, and automatically saves all calculations to a JSON file for record-keeping.

## Recent Updates (October 25, 2025)

### Design Changes
- Completely redesigned with clean, professional academic aesthetic
- Integrated Badya University logo (15% larger than initial design)
- Removed animated effects on logo for a more professional appearance
- Color scheme based on university branding: blue (#2B5BA8), orange (#D97941), and white
- Color-coded result cards matching health categories

### Data Storage
- Implemented JSON file storage system for all BMI calculations
- All user inputs (mass, height, BMI) are automatically saved to `bmi-calculations.json`
- Each calculation includes a timestamp for record-keeping
- Backend API endpoints:
  - POST `/api/bmi-calculations` - Save new calculation
  - GET `/api/bmi-calculations` - Retrieve all calculations

## User Preferences

Preferred communication style: Simple, everyday language.

## Features

### BMI Calculation
- Input fields for mass (kg) and height (m)
- Comprehensive validation:
  - No zero or negative values
  - Maximum height: 3 meters
- Accurate BMI calculation using formula: BMI = mass / (height)²
- Results rounded to one decimal place

### Health Category Classification
The app provides detailed health guidance based on BMI ranges:

- **🩵 Underweight (BMI ≤ 18.4)** - Light blue message box
- **💚 Normal Weight (BMI 18.5-24.9)** - Green message box
- **💛 Overweight (BMI 25-29.9)** - Yellow message box
- **🧡 Obese (BMI 30-34.9)** - Orange message box
- **❤️ Extreme Obesity (BMI ≥ 35)** - Red message box

Each category includes:
- Emoji indicator
- Category name and description
- Three bullet points with specific health guidance

### Data Persistence
- All BMI calculations automatically saved to JSON file
- Includes mass, height, calculated BMI, and timestamp
- Data stored in `bmi-calculations.json` in project root

## System Architecture

### Frontend Architecture

**Framework & Build System**
- **React 18** with TypeScript for type-safe component development
- **Vite** as the build tool and development server for fast hot module replacement
- **Wouter** for lightweight client-side routing
- **TanStack Query** (React Query) for server state management and data mutations

**UI Component System**
- **shadcn/ui** component library built on Radix UI primitives
- **Tailwind CSS** for utility-first styling with custom design system
- Custom color palette for university branding
- Professional card-based layouts with generous spacing

**Form Management**
- **React Hook Form** for performant form state management
- **Zod** for schema validation and type inference
- **@hookform/resolvers** for seamless Zod integration

**Design System**
- Professional academic styling with blue and orange university colors
- Clean white backgrounds with subtle gradients
- Glass morphism effects with backdrop blur
- Responsive design for mobile and desktop

### Backend Architecture

**Server Framework**
- **Express.js** with TypeScript for API routing and middleware
- RESTful API endpoints for BMI calculation storage
- JSON file-based persistence system

**Data Storage**
- **JSON File Storage** - All BMI calculations stored in `bmi-calculations.json`
- **In-memory storage** for user data (development)
- Zod schema validation for all API requests

**API Endpoints**
- `POST /api/bmi-calculations` - Save new BMI calculation
  - Request: `{ mass: number, height: number, bmi: number }`
  - Response: `{ mass, height, bmi, timestamp }`
- `GET /api/bmi-calculations` - Retrieve all saved calculations
  - Response: Array of all calculations

### Data Model

**BMI Calculation Schema**
```typescript
{
  mass: number (positive)
  height: number (positive, max 3)
  bmi: number
  timestamp: string (ISO 8601)
}
```

### External Dependencies

**UI Component Libraries**
- **Radix UI** - Accessible, unstyled React primitives
- **lucide-react** - Icon library for visual elements
- **Tailwind CSS** with animation utilities

**Form & Validation**
- **React Hook Form** - Form state management
- **Zod** - Schema validation
- **drizzle-zod** - Schema to validation conversion

**Data Fetching**
- **@tanstack/react-query** - Server state management with mutations

**Utilities**
- **date-fns** - Date manipulation
- **nanoid** - Unique ID generation

## File Structure

```
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   └── bmi-calculator.tsx    # Main calculator component
│   │   ├── components/ui/           # Shadcn UI components
│   │   ├── lib/
│   │   │   └── queryClient.ts       # React Query setup
│   │   ├── App.tsx                  # Main app component
│   │   └── index.css                # Global styles
│   └── index.html
├── server/
│   ├── routes.ts                    # API endpoints
│   ├── storage.ts                   # JSON file storage logic
│   └── index.ts                     # Express server
├── shared/
│   └── schema.ts                    # Shared TypeScript types and Zod schemas
├── attached_assets/
│   └── 651d76fb8e3b4_image00002_1760985945320.png  # University logo
└── bmi-calculations.json            # Stored BMI data
```

## Privacy & Security

- All data is stored locally in JSON files
- No external data sharing
- Footer message: "Your data is secure and will not be shared with anyone."
- Input validation prevents invalid data submission

## Railway Deployment

### Recent Changes (October 29, 2025)

**Railway-Ready Configuration**
- Updated `server/index.ts` to serve static files from `dist/public` in production mode
- Changed default port from 5000 to 3000 (Railway-compatible, respects `process.env.PORT`)
- Added fallback routing to `index.html` for client-side routing support
- Verified build process creates correct structure: `dist/index.js` (backend) + `dist/public/` (frontend)

### Deployment Configuration

**Railway Settings:**
- **Build Command:** `npm install && npm run build`
- **Start Command:** `npm start`
- **Port:** Uses `process.env.PORT` (defaults to 3000)

**Build Process:**
1. `vite build` - Compiles React frontend to `dist/public/`
2. `esbuild` - Bundles Express backend to `dist/index.js`

**Production Server:**
- Serves static files from `dist/public/`
- Falls back to `index.html` for SPA routing
- API routes remain accessible at `/api/*`
- Listens on `0.0.0.0` for Railway compatibility

### Local Testing

```bash
# Build for production
npm run build

# Start production server
npm start
```

The application will be available at `http://localhost:3000` in production mode.
