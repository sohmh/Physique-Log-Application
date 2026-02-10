# Physique Log

A minimalist workout tracking application built to solve a personal problem - the need for a customizable, portable workout tracker that doesn't require carrying a notebook.

## The Problem

I had developed a practical system in a notebook to list workouts and track them daily. However, I faced two issues:
- It was tiresome to carry a notebook and pencil everywhere
- Existing apps on the Play Store didn't allow fully customized workouts with personal diagrams and daily tracking

## The Solution

I built Physique Log - a standalone mobile application that allows complete workout customization and daily progress tracking.

## Features

- **Custom Workout Library**: Create workouts with names, instructions, duration, and upload custom diagrams
- **Weekly Scheduling**: Assign different workouts to each day of the week
- **Daily Tracking**: View today's workouts automatically, with built-in timer and completion tracking
- **Analytics Dashboard**: Track workout streaks, completion rates, and view 30-day progress graphs
- **Offline-First**: All data stored locally - no internet required
- **Minimalist Design**: Black and white interface with Baskerville Old Face typography

## Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Storage**: Browser localStorage API
- **Data Visualization**: HTML5 Canvas for charts
- **Mobile Packaging**: Capacitor
- **Build Tools**: Node.js, npm

## Development Workflow

1. **Prototyping**: Built initial web application using HTML/CSS/JavaScript
2. **Design**: Implemented minimalist black and white aesthetic with custom typography
3. **Features**: Added workout management, scheduling, timer, and analytics
4. **Mobile Conversion**: Used Capacitor to package HTML app as native Android APK
5. **Build Process**: 
   - Installed Node.js and Capacitor CLI
   - Configured project with `npx cap init`
   - Added Android platform
   - Built APK using Android Studio
6. **Deployment**: Installed directly on Android device via APK sideloading

## Installation

### For Users
1. Download the APK from [Releases](releases)
2. Enable "Install from Unknown Sources" on your Android device
3. Install the APK

### For Developers
```bash
# Clone the repository
git clone https://github.com/yourusername/physique-log.git
cd physique-log

# Install dependencies
npm install

# Add Android platform
npx cap add android

# Open in Android Studio to build APK
npx cap open android
```

## Screenshots

[Add screenshots of the app here]

## What I Learned

- Converting web applications to native mobile apps using Capacitor
- Implementing offline-first data architecture with localStorage
- Building custom data visualizations with HTML5 Canvas
- Android app packaging and APK generation workflow
- The entire mobile development build chain from HTML to installable app

## Future Enhancements

- Cloud backup and sync
- Exercise video demonstrations
- Rest day recommendations
- Workout templates library
- Export workout history as CSV

## License

MIT License - feel free to use this project for learning purposes
