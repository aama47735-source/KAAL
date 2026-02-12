# KAAL
> Your AI-powered executive function assistant for deep work mastery

![KAAL Banner](https://images.unsplash.com/photo-1484480974693-6ca0a78fb36b?w=1200&h=300&fit=crop)

## 🎯 Problem Statement

**The Crisis of Student Productivity:**

In today's academic environment, students face an unprecedented crisis of focus and productivity. With the constant bombardment of notifications, social media distractions, and the pressure to multitask across multiple subjects and deadlines, the ability to engage in deep, meaningful study sessions has become increasingly rare.

**Key Challenges Students Face:**

1. **Fragmented Attention** - Students are interrupted every 3-5 minutes on average, destroying their ability to enter flow states necessary for complex learning and problem-solving.

2. **Overwhelming Task Lists** - With assignments, projects, exams, extracurricular activities, and personal commitments, students struggle to prioritize what truly matters, leading to last-minute cramming and burnout.

3. **Lack of Self-Awareness** - Most students don't track their actual productive hours, energy patterns, or focus quality, making it impossible to optimize their study habits scientifically.

4. **Procrastination Epidemic** - Without structured accountability systems, students delay important academic work until deadlines loom, resulting in stress, poor quality output, and compromised mental health.

5. **No Personalized Guidance** - Traditional planners and generic productivity apps don't adapt to individual learning patterns, energy cycles, or subject-specific requirements.

**The Real Impact:**
- 📉 Average student concentration span has dropped from 12 minutes to less than 8 minutes
- 😰 70% of students report feeling overwhelmed by their workload
- 📱 Students check their phones 96+ times per day, fragmenting study sessions
- 🌙 Sleep deprivation and burnout affect 60% of college students
- 📊 Only 20% of study time is actually productive deep work

**Our Solution: KAAL**

KAAL is an AI-powered executive function assistant specifically designed to help students reclaim their focus, master deep work, and achieve academic excellence without burnout. By combining intelligent task prioritization, focus session tracking, energy management, and AI-driven insights, KAAL transforms how students approach their academic responsibilities.

Unlike generic todo apps, KAAL understands the unique challenges of student life - exam preparation, project deadlines, energy fluctuations, and the need for sustainable productivity habits. It's not just about doing more; it's about doing what matters most, when you're at your cognitive best.

---

## ✨ Features

### 🧠 AI-Powered Intelligence
- **Gemini AI Integration** - Context-aware task suggestions and intelligent insights
- **Smart Nudge System** - Non-intrusive reminders during focus sessions
- **AI Control Center** - Centralized AI configuration and prompt customization
- **Break Suggestions** - AI-driven break timing based on session duration and energy levels

### 📋 Advanced Task Management
- **Full CRUD Operations** - Create, read, update, and delete tasks with real-time sync
- **Task Prioritization** - Urgent, In Focus, and Backlog organization
- **Project Association** - Link tasks to projects with color-coded labels
- **Time Estimation** - Track estimated vs actual time spent
- **Drag-and-Drop** - Intuitive task reordering (UI ready)

### 🎨 Beautiful User Experience
- **Glass Morphism Design** - Elegant frosted glass aesthetic with backdrop blur
- **Staggered Animations** - Sophisticated "settle" and "fadeInUp" animations across 18 screens
- **Typography System** - Inter for UI, Playfair Display for headers
- **Consistent Color Palette** - #F8F9FA background, #111827 primary, #6B7280 secondary
- **Refraction Effects** - Subtle border lighting on cards

### ⚡ Productivity Features
- **Focus Session Panel** - Pomodoro-style timer with session tracking
- **Energy Hub** - Track your energy levels throughout the day
- **Daily Checkout** - End-of-day reflection and analytics
- **Timeline View** - Visual calendar with event management
- **Analytics Dashboard** - Comprehensive productivity insights with charts
- **Save States** - Snapshot your workspace for quick context switching

### 🔐 Backend & Security
- **Supabase Integration** - 14-table PostgreSQL database schema
- **Row-Level Security (RLS)** - User data isolation
- **Real-time Sync** - Live updates across all screens
- **Edge Function Proxy** - Secure AI API key management
- **Multi-user Support** - Profile system with custom avatars

### ♿ Accessibility (WCAG 2.1 AA Compliant)
- **Keyboard Navigation** - Full keyboard support with focus indicators
- **Screen Reader Support** - Comprehensive ARIA labels and semantic HTML
- **Skip Navigation** - Jump to main content
- **Touch Targets** - Minimum 44px tap targets on mobile
- **Focus States** - Clear visual focus indicators (2px solid rings)

### 📱 Responsive Design
- **Desktop-First Approach** - Optimized for desktop productivity workflows
- **Mobile Navigation** - Bottom nav bar with hamburger menu for mobile devices
- **Adaptive Layouts** - Responsive grid systems across all screens
- **Safe Area Support** - iOS notch/home indicator awareness

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** React 18 with TypeScript
- **Routing:** React Router v7
- **Styling:** Tailwind CSS v4.0
- **Animations:** Motion (Framer Motion successor)
- **UI Components:** Custom component library with shadcn/ui patterns
- **Icons:** Lucide React
- **Charts:** Recharts
- **Notifications:** Sonner v2.0.3

### Backend
- **Database:** Supabase (PostgreSQL)
- **Authentication:** Supabase Auth
- **Storage:** Supabase Storage (profile images, attachments)
- **Real-time:** Supabase Realtime subscriptions
- **Edge Functions:** Supabase Edge Functions (AI proxy)

### AI & Integrations
- **AI Model:** Google Gemini API (via secure Edge Function)
- **API Management:** Environment variables with Supabase secrets
- **Image Service:** Unsplash API for placeholder images

### Development Tools
- **Build Tool:** Vite
- **Package Manager:** npm
- **Version Control:** Git & GitHub
- **Code Quality:** TypeScript strict mode

---

## 📦 Installation

### Prerequisites
- Node.js 18+ and npm
- Supabase account
- Google Gemini API key

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/kaal.git
cd kaal
```

### 2️⃣ Install Dependencies
```bash
npm install
```

### 3️⃣ Set Up Supabase

#### Create a Supabase Project
1. Go to [supabase.com](https://supabase.com) and create a new project
2. Copy your project URL and anon key

#### Run Database Migrations
Execute the SQL files in this order in your Supabase SQL Editor:

```bash
# Run migrations in order:
1. supabase/migrations/001_initial_schema.sql
2. supabase/migrations/003_create_user_profiles.sql
3. supabase/migrations/005_add_missing_tables.sql
4. supabase/migrations/002_fix_task_stats_security.sql
5. supabase/migrations/004_apply_all_security_fixes.sql
6. supabase/migrations/006_sync_profile_from_auth_metadata.sql
```

Or use the complete schema:
```bash
# All-in-one schema (recommended for fresh setup)
supabase-schema-final.sql
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Supabase Configuration
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# AI Configuration (Optional - can be stored in Supabase)
VITE_GEMINI_API_KEY=your_gemini_api_key
```

### 5️⃣ Set Up AI Edge Function (Optional but Recommended)

For secure AI key management:

1. Deploy the Edge Function to Supabase:
```bash
# Install Supabase CLI
npm install -g supabase

# Link to your project
supabase link --project-ref your-project-ref

# Deploy the AI proxy function
supabase functions deploy server
```

2. Add your Gemini API key to Supabase secrets:
```bash
supabase secrets set GEMINI_API_KEY=your_gemini_api_key
```

### 6️⃣ Run the Application

```bash
# Development mode
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The app will be available at `http://localhost:5173`

### 7️⃣ Create Your First Account

1. Navigate to the signup page
2. Create an account with email/password
3. Complete your profile setup
4. Start your first deep work session!

---

## 📸 Screenshots

### 🏠 Premium Dashboard
![Dashboard Sc<img width="1918" height="909" alt="Screenshot 2026-02-12 152521" src="https://github.com/user-attachments/assets/3ebb7bc3-81d0-4692-a3dc-3da156ddbd19" />
<img width="1918" height="909" alt="Screenshot 2026-02-12 152521" src="https://github.com/user-attachments/assets/3ebb7bc3-81d0-4692-a3dc-3da156ddbd19" />
reenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Dashboard+Screenshot)
*Main dashboard with focus metrics, task overview, and AI insights*

### ✅ Task Management
![Tasks Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Tasks+Screenshot)
*Kanban-style task board with Urgent and In Focus columns*

### 🧠 Focus Session
![Focus Session Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Focus+Session+Screenshot)
*Immersive focus timer with AI nudges and progress tracking*

### 📊 Analytics Dashboard
![Analytics Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Analytics+Screenshot)
*Comprehensive productivity analytics with interactive charts*

### ⚡ Energy Hub
![Energy Hub Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Energy+Hub+Screenshot)
*Energy level tracking with mood indicators and patterns*

### 📅 Timeline & Calendar
![Calendar Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Calendar+Screenshot)
*Visual timeline with event management and weekly planning*

### 🎯 Daily Checkout
![Daily Checkout Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Daily+Checkout+Screenshot)
*End-of-day reflection and achievement tracking*

### 👤 Profile Settings
![Profile Screenshot](https://via.placeholder.com/1200x675/F8F9FA/111827?text=Profile+Screenshot)
*User profile with bio, avatar, and workspace customization*

---

## 👥 Team

**Team Name:** JAIRAM

### Team Members
- **AKULAPALLI JAYARAM** - Full Stack Developer & UI/UX Designer
  - Role: Lead developer, database architecture, AI integration, frontend development
  - Solo developer responsible for all aspects of the application

---

## 🗂️ Project Structure

```
kaal/
├── src/
│   ├── components/          # All UI components (18 major screens)
│   │   ├── PremiumHomeDashboard.tsx
│   │   ├── TasksScreen.tsx
│   │   ├── FocusSessionScreen.tsx
│   │   ├── AnalyticsScreen.tsx
│   │   ├── EnergyHubScreen.tsx
│   │   └── ... (13 more screens)
│   ├── context/             # React Context providers
│   │   ├── AIContext.tsx
│   │   ├── ProfileContext.tsx
│   │   ├── SettingsContext.tsx
│   │   └── AuthContext.tsx
│   ├── hooks/               # Custom React hooks
│   │   ├── useTasks.ts
│   │   ├── useProjects.ts
│   │   ├── useProfile.ts
│   │   └── ... (8 more hooks)
│   ├── services/            # API and data services
│   │   ├── supabase-client.ts
│   │   ├── task-service.ts
│   │   ├── gemini-service.ts
│   │   └── storage-service.ts
│   ├── utils/               # Utility functions
│   │   ├── accessibility.ts
│   │   └── profileDebugger.ts
│   ├── styles/              # Global styles
│   │   └── globals.css
│   ├── App.tsx              # Root component
│   ├── main.tsx             # Entry point
│   └── routes.ts            # Route configuration
├── supabase/
│   ├── migrations/          # Database migration files
│   └── functions/           # Edge Functions
│       └── server/          # AI proxy function
├── public/                  # Static assets
├── docs/                    # Documentation files
├── package.json
├── vite.config.ts
├── tsconfig.json
└── README.md
```

---

## 🚀 Database Schema Overview

KAAL uses a comprehensive 14-table Supabase database:

### Core Tables
- **`user_profiles`** - User information and settings
- **`tasks`** - Task management with full CRUD
- **`projects`** - Project organization
- **`task_history`** - Task modification audit trail

### Session & Productivity
- **`focus_sessions`** - Deep work session tracking
- **`daily_stats`** - Aggregated daily metrics
- **`energy_logs`** - Energy level tracking
- **`save_states`** - Workspace snapshots

### Scheduling & Events
- **`events`** - Calendar events
- **`reminders`** - Smart reminder system
- **`meetings`** - Meeting management

### Collaboration
- **`workspaces`** - Team workspace management
- **`backlog`** - Backlog item tracking

### Configuration
- **`api_keys`** - Secure API key storage

All tables include Row-Level Security (RLS) policies for data isolation.

---

## 🎨 Design System

### Colors
- **Background:** `#F8F9FA` (light gray)
- **Cards:** `rgba(255, 255, 255, 0.55)` with blur
- **Primary Text:** `#111827` (near black)
- **Secondary Text:** `#6B7280` (gray)
- **Accent:** `#4F46E5` (indigo)

### Typography
- **Headers:** Playfair Display (serif, elegant)
- **Body:** Inter (sans-serif, modern)
- **Code:** System monospace

### Animations
- **Settle:** Letter-spacing animation (1.2s cubic-bezier)
- **FadeInUp:** Opacity + translateY (0.8s ease-out)
- **Stagger Delays:** 0.1s, 0.2s, 0.3s, 0.4s

### Components
- **Glass Cards:** backdrop-blur(24px) + saturate(180%)
- **Border Radius:** 24px for cards, 12px for buttons
- **Shadows:** Subtle, layered shadows for depth

---

## 🔒 Security Features

- ✅ Row-Level Security (RLS) on all tables
- ✅ Secure API key storage in Supabase Edge Functions
- ✅ Environment variable management
- ✅ SQL injection prevention via Supabase client
- ✅ XSS protection via React's built-in escaping
- ✅ HTTPS enforcement in production
- ✅ JWT-based authentication

---

## ♿ Accessibility Compliance

KAAL meets **WCAG 2.1 Level AA** standards:

- ✅ Semantic HTML5 elements
- ✅ ARIA labels and roles
- ✅ Keyboard navigation (Tab, Enter, Escape, Arrow keys)
- ✅ Focus indicators (visible and high contrast)
- ✅ Screen reader support
- ✅ Skip navigation links
- ✅ Minimum touch target sizes (44px)
- ✅ Color contrast ratios (4.5:1 for text)
- ✅ Error identification and suggestions

---

## 🧪 Testing the Application

### Test User Accounts
For hackathon demo purposes, you can create test accounts:

```
Email: demo@kaal.app
Password: demo123456
```

### Key Features to Test

1. **Sign Up & Profile Setup**
   - Create account → Set up profile → Upload avatar

2. **Task Management**
   - Create task → Edit task → Toggle complete → Delete task

3. **Focus Sessions**
   - Start session → Receive AI nudges → Complete session → View stats

4. **Analytics**
   - View charts → Filter by date range → Export data

5. **Energy Tracking**
   - Log energy levels → View patterns → Get AI insights

6. **Calendar & Timeline**
   - Create events → Drag to reschedule → Set reminders

---

## 📝 Future Scope

### Planned Features
- 🔄 **Real-time Collaboration** - Shared workspaces with live cursors
- 📱 **Mobile App** - Native iOS/Android apps with offline support
- 🎤 **Voice Commands** - Hands-free task creation and session control
- 🔗 **Calendar Integrations** - Google Calendar, Outlook sync
- 📊 **Advanced Analytics** - ML-powered productivity predictions
- 🎯 **Goal Tracking** - OKR/KPI management system
- 🌙 **Focus Modes** - Deep work, creative, admin modes
- 🎨 **Theme Customization** - Dark mode, custom color schemes
- 📧 **Email Digest** - Daily/weekly productivity summaries
- 🏆 **Gamification** - Achievements, streaks, leaderboards

### Technical Improvements
- ⚡ **Performance Optimization** - Code splitting, lazy loading
- 🧪 **Testing Suite** - Unit, integration, and E2E tests
- 📖 **API Documentation** - Public API for third-party integrations
- 🔧 **Admin Dashboard** - User management, analytics, system health
- 🌐 **Internationalization** - Multi-language support
- 📦 **Desktop App** - Electron wrapper for offline usage

---

## 📚 Documentation

- [Installation Guide](./ADD-YOUR-API-KEY.md)
- [AI Setup Guide](./AI-SETUP-GUIDE.md)
- [Database Schema](./supabase-schema-final.sql)
- [Accessibility Guide](./UX_ACCESSIBILITY_GUIDE.md)
- [Deployment Guide](./DEPLOY_TO_VERCEL.md)
- [Contribution Guidelines](./guidelines/Guidelines.md)

---

## 🐛 Known Issues & Troubleshooting

### Common Issues

**Issue:** Tasks not syncing in real-time
- **Solution:** Check Supabase connection status, ensure RLS policies are applied

**Issue:** AI suggestions not working
- **Solution:** Verify Gemini API key is set in Edge Function secrets

**Issue:** Profile image upload fails
- **Solution:** Check Supabase Storage bucket permissions and CORS settings

**Issue:** Animations not playing
- **Solution:** Ensure browser supports CSS animations and `prefers-reduced-motion` is not enabled

For more troubleshooting, see [MASTER_TROUBLESHOOTING.md](./MASTER_TROUBLESHOOTING.md)

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the GNUAGPL License - see the [LICENSE.md](./LICENSE.md) file for details.

---

## 🙏 Acknowledgments

- **SAI University FOSS Club** - For organizing this hackathon
- **Supabase** - For the incredible backend platform
- **Google Gemini** - For AI capabilities
- **shadcn/ui** - For component inspiration
- **Unsplash** - For beautiful placeholder images
- **Lucide Icons** - For the comprehensive icon set

---

## 📞 Contact

**Project Repository:** [https://github.com/your-username/kaal](https://github.com/your-username/kaal)

**Team JAIRAM**
- Developer: AKULAPALLI JAYARAM
- Hackathon: SAI University FOSS Club Hackathon 2026
- Submission Date: Thursday, February 12, 2026

---

<div align="center">

**Built with ❤️ by Team JAIRAM for SAI University FOSS Club Hackathon 2026**

*Empowering deep work, one session at a time.*

</div>
