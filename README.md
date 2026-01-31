# Smart Campus Portal

A comprehensive AI-Powered Smart Campus Portal built for the "AI for Smart Campus and Student Life" hackathon theme. This modern web application provides students with an intelligent, integrated platform for managing their campus life.

## 🚀 Features

### 1. AI Chat Assistant
- **Anthropic Claude Integration**: Intelligent chatbot powered by Claude API
- **Campus-Specific Knowledge**: Handles queries about campus, courses, facilities, and procedures
- **Conversation History**: Maintains chat history with timestamps
- **Quick Actions**: Pre-defined buttons for common questions
- **Real-time Responses**: Instant AI-powered assistance

### 2. Smart Timetable & Personalized Schedule
- **Interactive Calendar**: Color-coded subjects with weekly/daily views
- **Export Functionality**: PDF and iCal format exports
- **Auto-sync**: Integrates with student profile
- **Responsive Design**: Works seamlessly on all devices

### 3. Real-Time Alert System
- **Push Notifications**: Timetable changes, class cancellations, room modifications
- **Emergency Alerts**: Important announcements and safety notifications
- **Event Reminders**: 24hr and 1hr advance notifications
- **Customizable Preferences**: User-controlled notification settings

### 4. Campus Navigation
- **Interactive Map**: SVG-based campus map with building locations
- **AI-Powered Routing**: Shortest path calculations with turn-by-turn directions
- **Search Functionality**: Find specific locations quickly
- **Points of Interest**: Library, cafeteria, labs, departments marked

### 5. Events Management
- **Event Discovery**: Browse upcoming campus events
- **Category Filters**: Academic, cultural, sports, technical events
- **Registration System**: RSVP functionality with participant limits
- **Calendar Integration**: Add events to personal calendar

### 6. Hackathon Registration
- **Multi-step Form**: Team formation and registration
- **Problem Statements**: Detailed challenge descriptions
- **Team Management**: Add/remove team members
- **Submission Portal**: Project submission interface

### 7. Announcements & Notices
- **Dynamic Feed**: Latest announcements from administration
- **Department Filters**: Filter by department and category
- **Priority System**: High, medium, low priority notices
- **Pin Important**: Pin critical announcements

### 8. Issue Reporting System
- **Complaint Submission**: Infrastructure, facilities, technical issues
- **Photo Upload**: Visual documentation of issues
- **Status Tracking**: Real-time status updates (submitted, in-progress, resolved)
- **Category Management**: Organized issue categorization

### 9. Rules & Policies
- **Digital Handbook**: Comprehensive campus policies
- **Search Functionality**: Find specific rules quickly
- **FAQ Section**: Common questions and answers
- **PDF Download**: Offline access to handbook

### 10. Notification Center
- **Unified Notifications**: All alerts in one place
- **Read/Unread Management**: Mark notifications as read/unread
- **Category Filtering**: Filter by notification type
- **Preference Settings**: Customize notification delivery

## 🛠 Technology Stack

### Frontend
- **Next.js 14**: React framework with App Router
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Modern icon library
- **Framer Motion**: Smooth animations

### Backend
- **Next.js API Routes**: Serverless API endpoints
- **MongoDB**: Document database (configurable)
- **JWT Authentication**: Secure user authentication
- **Anthropic Claude API**: AI chat functionality

### Additional Libraries
- **React Hook Form**: Form management
- **React Hot Toast**: Notification system
- **Date-fns**: Date manipulation
- **jsPDF**: PDF generation
- **Socket.io**: Real-time notifications

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn
- MongoDB (local or cloud)
- Anthropic API key

### 1. Clone the Repository
```bash
git clone <repository-url>
cd smart-campus-portal
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Environment Configuration
Create a `.env.local` file in the root directory:

```env
ANTHROPIC_API_KEY=your_anthropic_api_key_here
MONGODB_URI=mongodb://localhost:27017/smart-campus
JWT_SECRET=your_jwt_secret_here
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret_here
```

### 4. Database Setup
- Install MongoDB locally or use MongoDB Atlas
- Update the `MONGODB_URI` in your `.env.local` file
- The application will automatically create collections on first run

### 5. API Keys Setup
- **Anthropic Claude API**: 
  - Sign up at [Anthropic Console](https://console.anthropic.com/)
  - Create an API key
  - Add to `ANTHROPIC_API_KEY` in `.env.local`

### 6. Run the Development Server
```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms
- **Netlify**: Configure build settings for Next.js
- **Railway**: Add environment variables and deploy
- **DigitalOcean**: Use App Platform with Node.js

## 📱 PWA Features

The application is PWA-ready with:
- **Offline Functionality**: Core features work offline
- **Install Prompt**: Add to home screen capability
- **Push Notifications**: Real-time alerts
- **Responsive Design**: Mobile-first approach

## 🔧 Configuration

### Customization Options
- **College Branding**: Update colors in `tailwind.config.js`
- **Campus Map**: Replace SVG map in `Navigation.tsx`
- **API Endpoints**: Modify routes in `/app/api/`
- **Database Schema**: Update types in `/app/types/index.ts`

### Feature Toggles
Enable/disable features by modifying the sidebar menu in `Sidebar.tsx`:

```typescript
const menuItems = [
  { id: 'dashboard', label: 'Dashboard', icon: Home },
  { id: 'chat', label: 'AI Assistant', icon: MessageCircle },
  // Add or remove features here
];
```

## 🧪 Testing

### Demo Mode
The application includes a demo mode for testing:
- Click "Demo Login" on the login screen
- All features are accessible with mock data
- No database connection required for basic testing

### API Testing
Test API endpoints using tools like Postman:
- `GET /api/auth/me` - User authentication
- `POST /api/chat` - AI chat functionality
- `GET /api/events` - Events data
- `POST /api/issues` - Issue reporting

## 📊 Performance Optimization

### Built-in Optimizations
- **Code Splitting**: Automatic route-based splitting
- **Image Optimization**: Next.js Image component
- **Caching**: API response caching
- **Lazy Loading**: Component lazy loading

### Performance Monitoring
- Use Next.js built-in analytics
- Monitor Core Web Vitals
- Track API response times

## 🔒 Security Features

- **JWT Authentication**: Secure token-based auth
- **Input Validation**: Form validation and sanitization
- **CORS Protection**: Cross-origin request security
- **Environment Variables**: Secure API key storage

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in the GitHub repository
- Check the documentation in `/docs` folder
- Review the FAQ section in the Rules & Policies component

## 🎯 Future Enhancements

- **Mobile App**: React Native version
- **Advanced Analytics**: Student behavior insights
- **Integration APIs**: LMS and ERP system integration
- **Voice Assistant**: Voice-controlled navigation
- **AR Campus Tour**: Augmented reality features
- **Blockchain Certificates**: Secure credential verification

---

**Built with ❤️ for the Smart Campus Hackathon 2024**