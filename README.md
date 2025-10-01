# Shuddhata Watch - Food Safety Platform

A comprehensive web application for detecting food adulteration and ensuring food safety through crowdsourced testing and community-driven alerts.

## 🚀 Features

### Core Features
- **Dashboard**: Real-time statistics, safety scores, and community alerts
- **Food Testing Interface**: Step-by-step testing process with device integration
- **Interactive Safety Map**: Geographic visualization of adulteration hotspots
- **Test History & Analytics**: Personal test logs with trend analysis
- **Community Features**: Public safety feed and alert subscriptions
- **Educational Hub**: Adulterant database and testing instructions

### Technical Features
- **Modern UI/UX**: Built with React 18, TypeScript, and Tailwind CSS
- **Responsive Design**: Mobile-first approach with smooth animations
- **Real-time Updates**: Live data visualization and community alerts
- **Progressive Web App**: Installable with offline capabilities
- **Accessibility**: WCAG 2.1 AA compliant

## 🛠️ Technology Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Animations**: Framer Motion
- **Routing**: React Router DOM
- **Charts**: Recharts (ready for integration)
- **Maps**: Mapbox GL (ready for integration)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd shuddhata-watch
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   └── Navbar.tsx     # Navigation component
├── pages/              # Page components
│   ├── Dashboard.tsx   # Main dashboard
│   ├── TestInterface.tsx # Food testing interface
│   ├── SafetyMap.tsx   # Interactive map
│   ├── TestHistory.tsx # Test history & analytics
│   ├── Community.tsx   # Community features
│   └── EducationalHub.tsx # Educational content
├── data/               # Mock data and types
│   └── mockData.ts     # Sample data for development
├── types/              # TypeScript type definitions
│   └── index.ts        # Application types
├── App.tsx             # Main application component
├── main.tsx           # Application entry point
└── index.css          # Global styles and Tailwind
```

## 🎨 Design System

### Color Palette
- **Primary**: Green (#10B981) - Safety and purity
- **Warning**: Amber (#F59E0B) - Moderate risk
- **Danger**: Red (#EF4444) - High risk
- **Neutral**: Modern grays for balance

### Typography
- **Font Family**: Inter (Google Fonts)
- **Responsive**: Mobile-first design approach

### Components
- **Cards**: Reusable card components with hover effects
- **Buttons**: Primary and secondary button variants
- **Forms**: Consistent form styling with validation
- **Animations**: Smooth transitions and micro-interactions

## 🔧 Configuration

### Tailwind CSS
The project uses Tailwind CSS with custom configuration:
- Custom color palette for safety levels
- Responsive breakpoints
- Custom animations and transitions
- Form styling with @tailwindcss/forms plugin

### Environment Variables
Create a `.env` file for configuration:
```env
VITE_MAPBOX_TOKEN=your_mapbox_token_here
VITE_API_URL=your_api_endpoint_here
```

## 📱 Features in Detail

### 1. Dashboard
- Welcome interface with mission statement
- Quick test button for immediate testing
- Live statistics (total tests, adulterants detected, active users)
- Recent community alerts feed
- Safety score widget for user's location

### 2. Food Testing Interface
- Interactive food type selection
- Step-by-step testing process
- Bluetooth device connection simulation
- Real-time progress indicators
- Color-coded results with severity levels

### 3. Safety Map
- Geographic visualization of test results
- Filter controls for food types and severity
- Search functionality for locations
- Zoom/pan controls with smooth navigation
- Real-time marker clustering

### 4. Test History & Analytics
- Chronological test log with detailed results
- Filtering by safety level and time range
- Export functionality (PDF/CSV)
- Trend analysis and visual charts
- Comparison tools for different locations

### 5. Community Features
- Public safety feed with community posts
- Alert subscription system
- Safety tips and educational content
- Reporting system for suspicious vendors
- Community statistics and engagement metrics

### 6. Educational Hub
- Comprehensive adulterant database
- Testing instructions for different food types
- Health impact calculator
- Safe vendor directory with ratings
- Educational resources and guides

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Vercel
```bash
npm install -g vercel
vercel
```

### Deploy to Netlify
```bash
npm run build
# Upload dist/ folder to Netlify
```

## 🔮 Future Enhancements

### Planned Features
- **Real-time Map Integration**: Actual Mapbox integration
- **Chart Visualizations**: Recharts implementation
- **PWA Features**: Service workers and offline support
- **Dark Mode**: Toggle with smooth transitions
- **Multi-language Support**: Internationalization
- **Advanced Analytics**: Machine learning insights
- **Social Sharing**: Custom result cards
- **Gamification**: Testing streaks and badges

### Technical Improvements
- **State Management**: Zustand or Redux Toolkit
- **API Integration**: Real backend services
- **Testing**: Jest and React Testing Library
- **Performance**: Code splitting and lazy loading
- **Security**: Authentication and authorization
- **Monitoring**: Error tracking and analytics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **React Team**: For the amazing framework
- **Tailwind CSS**: For the utility-first CSS framework
- **Lucide**: For the beautiful icons
- **Framer Motion**: For smooth animations
- **Community**: For feedback and contributions

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

---

**Shuddhata Watch** - Making food safer, one test at a time. 🛡️
"# Shuddhata-Watch" 
