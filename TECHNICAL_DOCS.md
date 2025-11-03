# Woxsen MUN 2025 - Technical Documentation

## Table of Contents
1. [System Architecture](#system-architecture)
2. [Component Hierarchy](#component-hierarchy)
3. [State Management](#state-management)
4. [Form Flow](#form-flow)
5. [Data Flow](#data-flow)
6. [Routing](#routing)
7. [Persistence](#persistence)
8. [Validation](#validation)
9. [Error Handling](#error-handling)
10. [Performance Considerations](#performance-considerations)
11. [Security](#security)
12. [Deployment](#deployment)
13. [Testing](#testing)
14. [Troubleshooting](#troubleshooting)

## System Architecture

The application is a single-page application (SPA) built with:

- **Frontend Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS with shadcn/ui components
- **State Management**: React Context API
- **Routing**: React Router v6
- **Form Handling**: React Hook Form
- **Icons**: Lucide React
- **Development Server**: Vite Dev Server

## Component Hierarchy

```
src/
├── App.tsx                    # Root component
├── main.tsx                   # Entry point
├── components/
│   ├── FormNavigation.tsx     # Navigation between form steps
│   └── steps/
│       ├── Step1University.tsx
│       ├── Step2Personal.tsx
│       ├── Step3Education.tsx
│       ├── Step4Delegation.tsx
│       ├── Step5Emergency.tsx
│       └── Step6Review.tsx
├── contexts/
│   └── RegistrationContext.tsx
└── pages/
    ├── Index.tsx
    ├── Register.tsx
    └── NotFound.tsx
```

## State Management

### Registration Context

The `RegistrationContext` is the single source of truth for the application state:

```typescript
interface FormData {
  // University
  isWoxsen: boolean;
  registrationFee: number;
  
  // Personal Information
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
  dateOfBirth: string;
  gender: string;
  
  // Education
  institution: string;
  degree: string;
  yearOfStudy: string;
  major: string;
  munExperience: string;
  
  // ... other fields
}

interface RegistrationContextType {
  formData: FormData;
  setFormData: React.Dispatch<React.SetStateAction<FormData>>;
  currentStep: number;
  nextStep: () => Promise<boolean>;
  prevStep: () => void;
  goToStep: (step: number) => void;
  totalSteps: number;
}
```

## Form Flow

1. **Step 1: University Information**
   - User selects if they are a Woxsen student or external delegate
   - Dynamic pricing is applied based on selection

2. **Step 2: Personal Information**
   - Basic personal details collection
   - Form validation for required fields

3. **Step 3: Education Details**
   - Academic information collection
   - MUN experience tracking

4. **Step 4: Delegation Preferences**
   - Committee and country preferences
   - Special requests

5. **Step 5: Emergency Contact**
   - Emergency contact information
   - Medical and dietary information

6. **Step 6: Review & Submit**
   - Summary of all entered information
   - Final submission

## Data Flow

1. **Initialization**
   - App loads and initializes the `RegistrationProvider`
   - Checks for existing form data in `localStorage`

2. **Form Interaction**
   - User input updates the context state
   - State changes trigger re-renders of dependent components
   - Form data is persisted to `localStorage` on each change

3. **Navigation**
   - Next/Previous buttons update the current step
   - URL updates to reflect current step

4. **Submission**
   - Final validation
   - Data is added to `munRegistrations` in `localStorage`
   - User is redirected to home with success message

## Routing

The application uses React Router v6 for navigation:

```tsx
<Routes>
  <Route path="/" element={<Index />} />
  <Route path="/register" element={<Register />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

## Persistence

- **In-progress Forms**: Stored in `localStorage` under `munRegistrationData`
- **Submissions**: Saved to `munRegistrations` array in `localStorage`

## Validation

- Client-side validation using HTML5 constraints
- Custom validation rules in form components
- Error messages displayed inline
- Required field indicators

## Error Handling

- Form validation errors shown to user
- Global error boundary catches React errors
- Network errors during submission are displayed as toasts
- Console logging for debugging

## Performance Considerations

- Code splitting with React.lazy
- Memoization of expensive calculations
- Optimized re-renders with React.memo
- Lazy loading of non-critical components

## Security

- Input sanitization
- XSS protection
- Secure HTTP headers (via Vite)
- No sensitive data in URLs

## Deployment

### Build Process

```bash
# Install dependencies
npm install

# Create production build
npm run build
```

### Deployment Options

1. **Static Hosting**
   - Deploy `dist` directory to Netlify, Vercel, or GitHub Pages
   - No server required

2. **Docker**
   ```dockerfile
   FROM node:18-alpine as build
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   COPY . .
   RUN npm run build

   FROM nginx:alpine
   COPY --from=build /app/dist /usr/share/nginx/html
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

## Testing

### Unit Tests

```bash
# Run tests
npm test

# Run with coverage
npm test -- --coverage
```

### Testing Strategy

- Component tests with React Testing Library
- Context provider tests
- Form validation tests
- Navigation tests

## Troubleshooting

### Common Issues

1. **Form Not Submitting**
   - Check browser console for errors
   - Verify all required fields are filled
   - Ensure localStorage is not disabled

2. **State Not Persisting**
   - Check localStorage quota
   - Verify no errors during save
   - Check for conflicting browser extensions

3. **Styling Issues**
   - Clear browser cache
   - Verify Tailwind is properly configured
   - Check for class name conflicts

## Development Workflow

1. Create a feature branch
2. Make changes following the code style
3. Write tests for new features
4. Submit a pull request
5. Code review
6. Merge to main branch

## Future Improvements

1. **Backend Integration**
   - API endpoints for form submission
   - User authentication
   - Email notifications

2. **Enhanced Features**
   - File uploads (e.g., ID proof)
   - Payment gateway integration
   - Admin dashboard

3. **Performance**
   - Implement service workers for offline support
   - Optimize bundle size
   - Implement code splitting

## Support

For technical support, contact:
- Email: tech-support@woxsen-mun.in
- GitHub Issues: [https://github.com/your-repo/issues](https://github.com/your-repo/issues)
