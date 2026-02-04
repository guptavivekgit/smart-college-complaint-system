# Smart College Complaint & Maintenance System - Frontend

A modern, responsive React frontend for managing college facility complaints and maintenance requests with QR code scanning, real-time updates, and role-based dashboards.

## 🚀 Features

### Student Experience
- **QR Code Scanning**: Quick complaint filing with QR code location detection
- **Mobile-First Design**: Optimized for mobile devices with touch-friendly interfaces
- **Complaint Tracking**: Real-time status updates and history
- **Intuitive Forms**: Smart forms with validation and auto-completion

### Staff & Maintenance
- **Dashboard Analytics**: Visual charts and statistics
- **Complaint Management**: Easy assignment and status updates
- **Priority Handling**: Automated priority-based routing
- **Communication Tools**: Built-in commenting and notifications

### Administration
- **User Management**: Role-based access control
- **System Analytics**: Comprehensive reporting and insights
- **Settings Management**: Configurable system parameters
- **Data Visualization**: Interactive charts and graphs

## 🛠️ Tech Stack

- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom design system
- **Routing**: React Router v6
- **Forms**: React Hook Form with Zod validation
- **State Management**: React Query for server state
- **UI Components**: Lucide React icons
- **Notifications**: React Hot Toast
- **QR Scanning**: HTML5 QR Code Scanner
- **Charts**: Recharts for data visualization

## 📋 Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Backend API running on `http://localhost:5000`

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd smart-college-complaint-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Update `.env` with your configuration:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

## 🚀 Running the Application

### Development Mode
```bash
npm run dev
```

The application will start on `http://localhost:3000`

### Production Build
```bash
npm run build
npm run preview
```

## 📱 Responsive Design

The application is fully responsive and optimized for:

- **Mobile Devices** (320px+): Touch-optimized interface with swipe gestures
- **Tablets** (768px+): Balanced layout with enhanced interactions
- **Desktop** (1024px+): Full-featured interface with keyboard shortcuts

## 🔐 Authentication & Authorization

### Role-Based Access Control
- **Students**: File complaints, track status, provide feedback
- **Staff**: Review complaints, manage assignments, coordinate responses
- **Maintenance**: Handle assigned tasks, update status, add comments
- **Admin**: Full system access, user management, system configuration

### Login Credentials (Demo)
- **Admin**: admin@college.edu / admin123
- **Student**: alice.brown@college.edu / student123
- **Staff**: john.smith@college.edu / staff123
- **Maintenance**: sarah.johnson@college.edu / maintenance123

## 📱 QR Code Integration

### QR Code Features
- **Location Detection**: Automatic location parsing from QR codes
- **Manual Entry**: Fallback option for manual code input
- **Camera Access**: Native camera integration with permissions
- **Error Handling**: Graceful fallbacks and user guidance

### QR Code Format
```json
{
  "building": "Academic Building",
  "room": "Room 201",
  "floor": "2nd Floor",
  "description": "Near the main entrance"
}
```

## 🎨 Design System

### Color Palette
- **Primary**: Blue (#3b82f6)
- **Success**: Green (#22c55e)
- **Warning**: Amber (#f59e0b)
- **Error**: Red (#ef4444)
- **Neutral**: Gray scale (#f8fafc to #0f172a)

### Typography
- **Font**: Inter (system font fallback)
- **Weights**: 300, 400, 500, 600, 700
- **Sizes**: Responsive scaling from 12px to 48px

### Components
- **Buttons**: Multiple variants (primary, secondary, outline, ghost)
- **Cards**: Consistent shadow and border system
- **Forms**: Integrated validation and error states
- **Modals**: Accessible overlay system
- **Navigation**: Responsive header with mobile menu

## 📊 Dashboard Features

### Student Dashboard
- Quick action buttons for new complaints
- Recent complaints list with status indicators
- Statistics overview (pending, resolved, etc.)
- Help and support resources

### Staff Dashboard
- Complaint queue with filtering options
- Assignment management interface
- Performance metrics and analytics
- Communication tools

### Admin Dashboard
- System-wide statistics and charts
- User management interface
- Configuration settings
- Export and reporting tools

## 🔧 Development

### Project Structure
```
src/
├── components/          # Reusable UI components
│   ├── layout/         # Layout components (Header, etc.)
│   └── ui/             # Base UI components
├── contexts/           # React contexts (Auth, etc.)
├── pages/              # Page components
├── types/              # TypeScript type definitions
├── utils/              # Utility functions
├── hooks/              # Custom React hooks
└── styles/             # Global styles and Tailwind config
```

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript compiler

### Code Quality
- **TypeScript**: Full type safety
- **ESLint**: Code linting and formatting
- **Prettier**: Code formatting
- **Husky**: Git hooks for pre-commit checks

## 🌐 API Integration

### Endpoints Used
- `POST /api/auth/login` - User authentication
- `GET /api/complaints` - Fetch complaints
- `POST /api/complaints` - Create complaint
- `GET /api/users` - User management
- `GET /api/health` - Health check

### Error Handling
- Global error interceptors
- User-friendly error messages
- Automatic retry mechanisms
- Offline support considerations

## 📱 Mobile Features

### Touch Optimizations
- Large tap targets (44px minimum)
- Swipe gestures for navigation
- Pull-to-refresh functionality
- Touch-friendly form inputs

### Performance
- Lazy loading for images
- Code splitting by route
- Optimized bundle sizes
- Service worker for caching

## 🔒 Security Features

- **JWT Authentication**: Secure token-based auth
- **Role-Based Access**: Proper authorization checks
- **Input Validation**: Client and server-side validation
- **XSS Protection**: Sanitized user inputs
- **CSRF Protection**: Token-based request validation

## 🌍 Accessibility

- **WCAG 2.1 AA**: Compliance with accessibility standards
- **Keyboard Navigation**: Full keyboard support
- **Screen Reader**: Proper ARIA labels and roles
- **Color Contrast**: Sufficient contrast ratios
- **Focus Management**: Logical focus flow

## 📈 Performance Optimization

- **Bundle Size**: Optimized for fast loading
- **Image Optimization**: WebP format with fallbacks
- **Caching Strategy**: Service worker implementation
- **Code Splitting**: Route-based code splitting
- **Tree Shaking**: Unused code elimination

## 🚀 Deployment

### Build Process
1. TypeScript compilation
2. React build optimization
3. Asset optimization
4. Source map generation

### Environment Configuration
- Development: Local development setup
- Staging: Pre-production testing
- Production: Optimized production build

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Development Guidelines
- Follow TypeScript best practices
- Use semantic HTML5 elements
- Implement responsive design
- Add proper error handling
- Write meaningful commit messages

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues and questions:
- Create an issue in the repository
- Check the documentation
- Review the demo credentials
- Contact the development team

## 🔄 Updates & Changelog

### Version 1.0.0
- Initial release with core functionality
- Student complaint flow with QR scanning
- Basic dashboards for all user roles
- Mobile-responsive design
- Authentication and authorization system
