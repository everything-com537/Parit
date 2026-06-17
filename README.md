# par-it 🏌️

A comprehensive golfing platform that combines AI-powered swing analysis with interactive mini games and virtual golf course simulations.

## Features

### 🤖 AI Swing Analyzer
- Upload video of your golf swing
- Real-time pose detection and analysis
- Performance metrics and form feedback
- Historical swing comparisons
- Detailed improvement recommendations

### 🎮 Mini Games
- **Top Golf Challenge**: Hit targets and compete for accuracy
- **Short Game Master**: Practice chipping and pitching
- **Putting Challenge**: Test your precision on the green
- **Range Finder**: Drive accuracy and distance challenges

### ⛳ Virtual Courses
- **Course Simulator**: Hook videos to simulate playing on famous courses
- **Shot Tracking**: Track your shots across the course
- **Scorecard**: Digital scorecard with real-time scoring
- **Leaderboard**: Compete with friends

## Tech Stack

### Frontend
- **React** - UI framework
- **Next.js** - Framework and routing
- **TailwindCSS** - Styling
- **Three.js** - 3D golf course visualization
- **Framer Motion** - Animations

### Backend
- **Node.js/Express** - API server
- **Python/FastAPI** - AI/ML services
- **PostgreSQL** - Database
- **Redis** - Caching and real-time features

### AI/ML
- **MediaPipe** - Pose detection for swing analysis
- **TensorFlow** - ML models for form analysis
- **OpenCV** - Video processing

## Project Structure

```
par-it/
├── frontend/              # React/Next.js application
├── backend/               # Node.js/Express API
├── ai-service/            # Python ML services
├── database/              # Database schemas and migrations
└── docs/                  # Documentation
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- PostgreSQL 14+
- Redis 6+

### Installation

1. Clone the repository
```bash
git clone https://github.com/everything-com537/Parit.git
cd Parit
```

2. Install dependencies
```bash
npm install          # Frontend
cd backend && npm install
cd ../ai-service && pip install -r requirements.txt
```

3. Set up environment variables
```bash
cp .env.example .env
```

4. Start development servers
```bash
npm run dev           # Frontend on localhost:3000
npm run backend       # Backend on localhost:5000
npm run ai-service    # AI service on localhost:5001
```

## Features Breakdown

### Swing Analysis
- **Pose Detection**: 17+ body keypoints tracked
- **Swing Metrics**: 
  - Backswing length
  - Downswing speed
  - Impact position
  - Follow-through form
- **Feedback**: AI-generated tips for improvement

### Mini Games
- Real-time scoring
- Difficulty levels (beginner to pro)
- Leaderboards and achievements
- Replay functionality

### Course Simulator
- 18-hole courses from famous golf destinations
- Shot tracking with video overlay
- Wind and weather conditions
- Handicap calculations

## API Endpoints

### Swing Analysis
- `POST /api/swings/analyze` - Analyze a swing video
- `GET /api/swings/:id` - Get swing details
- `GET /api/swings/user/:userId` - Get user's swings

### Games
- `POST /api/games/topgolf/play` - Start a Top Golf game
- `POST /api/games/putting/score` - Submit putting score
- `GET /api/games/leaderboard` - Get game leaderboards

### Courses
- `GET /api/courses` - List available courses
- `POST /api/rounds/start` - Start a new round
- `POST /api/rounds/:id/shot` - Record a shot

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For support, email support@par-it.golf or open an issue on GitHub.

---

**par-it**: Analyze. Improve. Play. 🏌️
