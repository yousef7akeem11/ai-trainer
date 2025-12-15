<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Fitness Coach | Multi-Exercise Biomechanical Analysis</title>
    <!-- MediaPipe Pose CDN -->
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
    <!-- Animate.css for animations -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Montserrat:wght@800;900&family=Orbitron:wght@400;700&display=swap');

        :root {
            /* Color Themes */
            --theme-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --theme-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --theme-success: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            --theme-warning: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
            --theme-danger: linear-gradient(135deg, #ff6b6b 0%, #ffa8a8 100%);
            --theme-exercise: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            
            /* Dark Theme */
            --dark-1: #0a0a1a;
            --dark-2: #121230;
            --dark-3: #1a1a40;
            --glass-white: rgba(255, 255, 255, 0.1);
            --glass-border: rgba(255, 255, 255, 0.15);
            --text-primary: #ffffff;
            --text-secondary: #b3b3cc;
            --text-accent: #8a2be2;
            
            /* Exercise Colors */
            --pushup: #667eea;
            --squat: #43e97b;
            --lunge: #fa709a;
            --situp: #fee140;
            --shoulderpress: #4facfe;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: var(--dark-1);
            color: var(--text-primary);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Animated Background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            overflow: hidden;
        }

        .bg-particle {
            position: absolute;
            border-radius: 50%;
            background: var(--theme-primary);
            opacity: 0.1;
            animation: float 20s infinite linear;
        }

        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); }
            100% { transform: translateY(-1000px) rotate(720deg); }
        }

        .container {
            max-width: 1800px;
            margin: 0 auto;
            padding: 20px;
            position: relative;
            z-index: 1;
        }

        /* Header */
        .header {
            text-align: center;
            padding: 40px 0 30px;
            position: relative;
        }

        .header-glow {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 400px;
            height: 400px;
            background: var(--theme-primary);
            border-radius: 50%;
            filter: blur(120px);
            opacity: 0.3;
            animation: glowPulse 8s ease-in-out infinite;
        }

        @keyframes glowPulse {
            0%, 100% { opacity: 0.3; transform: translate(-50%, -50%) scale(1); }
            50% { opacity: 0.4; transform: translate(-50%, -50%) scale(1.1); }
        }

        .logo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            margin-bottom: 20px;
        }

        .logo-icon {
            width: 60px;
            height: 60px;
            background: var(--theme-primary);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            color: white;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 3.2rem;
            font-weight: 700;
            background: var(--theme-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
            letter-spacing: 1px;
        }

        .tagline {
            font-size: 1.2rem;
            color: var(--text-secondary);
            margin-top: 10px;
            font-weight: 300;
        }

        /* Main Layout */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr 480px;
            gap: 30px;
            margin-bottom: 40px;
        }

        /* Exercise Selector */
        .exercise-selector {
            background: var(--dark-2);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 30px;
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(10px);
        }

        .selector-title {
            font-size: 1.3rem;
            margin-bottom: 20px;
            color: var(--text-primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .exercise-grid {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 15px;
        }

        .exercise-btn {
            background: var(--dark-3);
            border: 2px solid transparent;
            border-radius: 15px;
            padding: 20px 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .exercise-btn:hover {
            transform: translateY(-5px);
            background: var(--dark-2);
        }

        .exercise-btn.active {
            border-color: var(--text-accent);
            background: rgba(138, 43, 226, 0.1);
            box-shadow: 0 10px 20px rgba(138, 43, 226, 0.2);
        }

        .exercise-icon {
            font-size: 28px;
            margin-bottom: 10px;
            display: block;
        }

        .exercise-name {
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--text-primary);
        }

        .exercise-btn.pushup.active { border-color: var(--pushup); background: rgba(102, 126, 234, 0.1); }
        .exercise-btn.squat.active { border-color: var(--squat); background: rgba(67, 233, 123, 0.1); }
        .exercise-btn.lunge.active { border-color: var(--lunge); background: rgba(250, 112, 154, 0.1); }
        .exercise-btn.situp.active { border-color: var(--situp); background: rgba(254, 225, 64, 0.1); }
        .exercise-btn.shoulderpress.active { border-color: var(--shoulderpress); background: rgba(79, 172, 254, 0.1); }

        /* Video Section */
        .video-section {
            background: var(--dark-2);
            border-radius: 25px;
            overflow: hidden;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            position: relative;
            border: 1px solid var(--glass-border);
        }

        #video {
            width: 100%;
            height: 650px;
            object-fit: cover;
            display: block;
            transform: scaleX(-1);
        }

        #canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        .video-overlay {
            position: absolute;
            bottom: 20px;
            left: 20px;
            right: 20px;
            background: linear-gradient(135deg, rgba(0, 0, 0, 0.85), rgba(0, 0, 0, 0.6));
            padding: 20px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid var(--glass-border);
        }

        .current-exercise {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 15px;
        }

        .exercise-badge {
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            background: var(--theme-primary);
            color: white;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .status-indicator {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: #ff4757;
            animation: blink 2s infinite;
        }

        .status-dot.active {
            background: #00ff88;
            animation: pulse 1s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.3); opacity: 0.7; }
        }

        #status-text {
            font-size: 1rem;
            color: var(--text-primary);
            font-weight: 500;
        }

        /* Dashboard */
        .dashboard {
            background: var(--dark-2);
            border-radius: 25px;
            padding: 30px;
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(20px);
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        /* Stats Section */
        .stats-section {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }

        .stat-card {
            background: linear-gradient(135deg, var(--dark-3), rgba(255, 255, 255, 0.05));
            border-radius: 20px;
            padding: 25px;
            text-align: center;
            border: 1px solid var(--glass-border);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .stat-card:hover {
            transform: translateY(-5px);
            border-color: var(--text-accent);
        }

        .stat-value {
            font-size: 3rem;
            font-weight: 700;
            background: var(--theme-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            line-height: 1;
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 0.9rem;
            color: var(--text-secondary);
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Exercise Info */
        .exercise-info {
            background: var(--dark-3);
            border-radius: 20px;
            padding: 25px;
            border: 1px solid var(--glass-border);
        }

        .info-header {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
        }

        .info-icon {
            width: 50px;
            height: 50px;
            background: var(--theme-primary);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            color: white;
        }

        .info-title {
            font-size: 1.4rem;
            font-weight: 600;
            color: var(--text-primary);
        }

        .info-description {
            color: var(--text-secondary);
            line-height: 1.6;
            margin-bottom: 20px;
        }

        .angle-requirements {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }

        .angle-req {
            background: rgba(255, 255, 255, 0.05);
            padding: 15px;
            border-radius: 12px;
            border-left: 4px solid var(--text-accent);
        }

        .angle-name {
            font-size: 0.9rem;
            color: var(--text-secondary);
            margin-bottom: 5px;
        }

        .angle-range {
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--text-primary);
        }

        /* Angle Analysis */
        .angle-analysis {
            background: var(--dark-3);
            border-radius: 20px;
            padding: 25px;
            border: 1px solid var(--glass-border);
        }

        .analysis-header {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 20px;
            color: var(--text-primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .angle-cards {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .angle-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .angle-card.correct {
            border-color: #00ff88;
            background: rgba(0, 255, 136, 0.05);
        }

        .angle-card.warning {
            border-color: #ffa502;
            background: rgba(255, 165, 2, 0.05);
        }

        .angle-card.error {
            border-color: #ff4757;
            background: rgba(255, 71, 87, 0.05);
            animation: shake 0.5s ease;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }

        .angle-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .angle-icon {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
        }

        .angle-name {
            font-weight: 500;
            color: var(--text-primary);
        }

        .angle-value {
            font-size: 1.8rem;
            font-weight: 700;
            font-family: 'Orbitron', sans-serif;
        }

        .angle-value.correct { color: #00ff88; }
        .angle-value.warning { color: #ffa502; }
        .angle-value.error { color: #ff4757; }

        /* Feedback Section */
        .feedback-section {
            background: var(--dark-3);
            border-radius: 20px;
            padding: 25px;
            border: 1px solid var(--glass-border);
            text-align: center;
        }

        #feedback-text {
            font-size: 1.2rem;
            font-weight: 600;
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: var(--theme-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            transition: all 0.3s ease;
        }

        /* Controls */
        .controls {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }

        .control-btn {
            padding: 18px;
            border: none;
            border-radius: 15px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            background: var(--dark-3);
            color: var(--text-primary);
            border: 1px solid var(--glass-border);
        }

        .control-btn:hover {
            transform: translateY(-3px);
            border-color: var(--text-accent);
        }

        #start-btn {
            background: var(--theme-primary);
            border: none;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
        }

        #reset-btn {
            background: var(--dark-3);
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 40px 0 30px;
            color: var(--text-secondary);
            border-top: 1px solid var(--glass-border);
            margin-top: 40px;
        }

        .footer-text {
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        /* Loading Screen */
        .loading {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--dark-1);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            transition: opacity 0.5s ease;
        }

        .loading-content {
            text-align: center;
            max-width: 600px;
            padding: 40px;
        }

        .loading-spinner {
            width: 80px;
            height: 80px;
            border: 4px solid rgba(138, 43, 226, 0.2);
            border-top: 4px solid var(--text-accent);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 30px;
        }

        .loading h2 {
            font-size: 2.5rem;
            background: var(--theme-primary);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 20px;
        }

        /* Responsive */
        @media (max-width: 1400px) {
            .main-grid {
                grid-template-columns: 1fr;
            }
            
            #video {
                height: 500px;
            }
        }

        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            h1 {
                font-size: 2.2rem;
            }
            
            .exercise-grid {
                grid-template-columns: repeat(3, 1fr);
            }
            
            .stats-section {
                grid-template-columns: 1fr;
            }
            
            .controls {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Animated Background -->
    <div class="bg-animation" id="bgAnimation"></div>

    <!-- Loading Screen -->
    <div id="loading" class="loading">
        <div class="loading-content">
            <div class="loading-spinner"></div>
            <h2 class="animate__animated animate__fadeIn">AI FITNESS COACH</h2>
            <p class="animate__animated animate__fadeIn" style="color: var(--text-secondary); margin-bottom: 20px;">
                Initializing Multi-Exercise Biomechanical Analysis System
            </p>
            <div class="tagline animate__animated animate__fadeIn animate__delay-1s">
                University Graduation Project • 5 Exercises • Real-Time AI Analysis
            </div>
        </div>
    </div>

    <div class="container">
        <!-- Header -->
        <header class="header">
            <div class="header-glow"></div>
            <div class="logo">
                <div class="logo-icon">
                    <i class="fas fa-dumbbell"></i>
                </div>
                <h1>AI FITNESS COACH</h1>
            </div>
            <p class="tagline">Real-Time Biomechanical Analysis for 5 Different Exercises</p>
        </header>

        <!-- Exercise Selector -->
        <div class="exercise-selector animate__animated animate__fadeInUp">
            <div class="selector-title">
                <i class="fas fa-running"></i>
                SELECT EXERCISE
            </div>
            <div class="exercise-grid">
                <div class="exercise-btn pushup active" data-exercise="pushup">
                    <i class="exercise-icon fas fa-user"></i>
                    <div class="exercise-name">PUSH-UPS</div>
                </div>
                <div class="exercise-btn squat" data-exercise="squat">
                    <i class="exercise-icon fas fa-arrows-alt-v"></i>
                    <div class="exercise-name">SQUATS</div>
                </div>
                <div class="exercise-btn lunge" data-exercise="lunge">
                    <i class="exercise-icon fas fa-walking"></i>
                    <div class="exercise-name">LUNGES</div>
                </div>
                <div class="exercise-btn situp" data-exercise="situp">
                    <i class="exercise-icon fas fa-bed"></i>
                    <div class="exercise-name">SIT-UPS</div>
                </div>
                <div class="exercise-btn shoulderpress" data-exercise="shoulderpress">
                    <i class="exercise-icon fas fa-arrow-up"></i>
                    <div class="exercise-name">SHOULDER PRESS</div>
                </div>
            </div>
        </div>

        <!-- Main Content -->
        <div class="main-grid">
            <!-- Video Section -->
            <div class="video-section animate__animated animate__fadeInLeft">
                <video id="video" autoplay playsinline></video>
                <canvas id="canvas"></canvas>
                
                <div class="video-overlay">
                    <div class="current-exercise">
                        <div class="exercise-badge" id="current-exercise-badge">
                            <i class="fas fa-user"></i>
                            <span>PUSH-UPS</span>
                        </div>
                        <div class="status-indicator">
                            <div class="status-dot" id="status-dot"></div>
                            <div id="status-text">Initializing Camera & AI Model...</div>
                        </div>
                    </div>
                    <div style="color: var(--text-secondary); font-size: 0.9rem;">
                        Stand 2-3m from camera • Ensure good lighting • Full body in frame
                    </div>
                </div>
            </div>

            <!-- Dashboard -->
            <div class="dashboard animate__animated animate__fadeInRight">
                <!-- Stats Section -->
                <div class="stats-section">
                    <div class="stat-card">
                        <div class="stat-value" id="rep-count">0</div>
                        <div class="stat-label">Correct Reps</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-value" id="form-score">100%</div>
                        <div class="stat-label">Form Accuracy</div>
                    </div>
                </div>

                <!-- Exercise Information -->
                <div class="exercise-info">
                    <div class="info-header">
                        <div class="info-icon" id="exercise-info-icon">
                            <i class="fas fa-user"></i>
                        </div>
                        <div class="info-title" id="exercise-title">PUSH-UPS</div>
                    </div>
                    <div class="info-description" id="exercise-description">
                        Keep body straight, lower until elbows reach 90°, push back up fully.
                    </div>
                    <div class="angle-requirements" id="angle-requirements">
                        <div class="angle-req">
                            <div class="angle-name">Elbow Angle</div>
                            <div class="angle-range">Down: ≤ 90° • Up: ≥ 160°</div>
                        </div>
                        <div class="angle-req">
                            <div class="angle-name">Body Alignment</div>
                            <div class="angle-range">Shoulder-Hip-Ankle ≥ 165°</div>
                        </div>
                    </div>
                </div>

                <!-- Angle Analysis -->
                <div class="angle-analysis">
                    <div class="analysis-header">
                        <i class="fas fa-chart-line"></i>
                        JOINT ANGLE ANALYSIS
                    </div>
                    <div class="angle-cards" id="angle-cards">
                        <!-- Angles will be dynamically inserted here -->
                    </div>
                </div>

                <!-- Feedback Section -->
                <div class="feedback-section">
                    <div id="feedback-text">Select an exercise and position yourself in frame</div>
                </div>

                <!-- Controls -->
                <div class="controls">
                    <button id="start-btn" class="control-btn">
                        <i class="fas fa-play"></i>
                        <span>Start Analysis</span>
                    </button>
                    <button id="reset-btn" class="control-btn">
                        <i class="fas fa-redo"></i>
                        <span>Reset Counter</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <footer>
            <p class="footer-text">AI Multi-Exercise Fitness Analysis System | University Graduation Project</p>
            <p class="footer-text">Real-time biomechanical analysis using MediaPipe Pose • 5 Exercises • Professional Grade</p>
        </footer>
    </div>

    <script>
        // ==============================================
        // GLOBAL VARIABLES AND CONSTANTS
        // ==============================================
        let pose = null;
        let video = null;
        let canvas = null;
        let ctx = null;
        let isRunning = false;
        let currentExercise = 'pushup';
        let repCount = 0;
        let formScore = 100;
        let bodyDetected = false;
        let errorState = {};

        // Exercise Definitions
        const EXERCISES = {
            pushup: {
                name: 'PUSH-UPS',
                icon: 'fas fa-user',
                description: 'Keep body straight, lower until elbows reach 90°, push back up fully.',
                angles: [
                    { name: 'Elbow Flexion', key: 'elbow', down: 90, up: 160, landmarks: ['shoulder', 'elbow', 'wrist'] },
                    { name: 'Body Alignment', key: 'body', min: 165, landmarks: ['shoulder', 'hip', 'ankle'] }
                ],
                errors: [
                    { condition: 'elbow < 90', joint: 'elbow', message: 'Elbow too deep' },
                    { condition: 'body < 165', joint: 'hip', message: 'Body not straight' }
                ],
                color: '#667eea'
            },
            squat: {
                name: 'SQUATS',
                icon: 'fas fa-arrows-alt-v',
                description: 'Keep back straight, lower until knees reach 100°, push through heels.',
                angles: [
                    { name: 'Knee Flexion', key: 'knee', down: 100, up: 160, landmarks: ['hip', 'knee', 'ankle'] },
                    { name: 'Back Alignment', key: 'back', min: 165, landmarks: ['shoulder', 'hip', 'knee'] }
                ],
                errors: [
                    { condition: 'knee < 100', joint: 'knee', message: 'Knee collapsing inward' },
                    { condition: 'back < 165', joint: 'hip', message: 'Back leaning forward' }
                ],
                color: '#43e97b'
            },
            lunge: {
                name: 'LUNGES',
                icon: 'fas fa-walking',
                description: 'Front knee at 90°, back knee lowered vertically, keep hips stable.',
                angles: [
                    { name: 'Front Knee', key: 'frontKnee', down: 100, landmarks: ['hip', 'knee', 'ankle'] },
                    { name: 'Hip Stability', key: 'hipStability', min: 170, landmarks: ['shoulder', 'hip', 'knee'] }
                ],
                errors: [
                    { condition: 'frontKnee < 90', joint: 'knee', message: 'Knee over toes' },
                    { condition: 'hipStability < 170', joint: 'hip', message: 'Unstable hips' }
                ],
                color: '#fa709a'
            },
            situp: {
                name: 'SIT-UPS',
                icon: 'fas fa-bed',
                description: 'Start lying down, curl up until torso reaches 90°, lower with control.',
                angles: [
                    { name: 'Hip Flexion', key: 'hipAngle', down: 160, up: 90, landmarks: ['shoulder', 'hip', 'knee'] },
                    { name: 'Upper Body', key: 'upperBody', min: 160, landmarks: ['ear', 'shoulder', 'hip'] }
                ],
                errors: [
                    { condition: 'hipAngle > 90', joint: 'hip', message: 'Partial movement' },
                    { condition: 'upperBody < 160', joint: 'shoulder', message: 'Jerky motion' }
                ],
                color: '#fee140'
            },
            shoulderpress: {
                name: 'SHOULDER PRESS',
                icon: 'fas fa-arrow-up',
                description: 'Start with elbows at 90°, press overhead fully, keep wrists aligned.',
                angles: [
                    { name: 'Elbow Extension', key: 'pressElbow', down: 90, up: 160, landmarks: ['shoulder', 'elbow', 'wrist'] },
                    { name: 'Shoulder Alignment', key: 'shoulderAlign', min: 170, landmarks: ['wrist', 'shoulder', 'hip'] }
                ],
                errors: [
                    { condition: 'pressElbow < 160', joint: 'elbow', message: 'Incomplete extension' },
                    { condition: 'shoulderAlign < 170', joint: 'shoulder', message: 'Asymmetrical arms' }
                ],
                color: '#4facfe'
            }
        };

        // MediaPipe Pose landmarks indices
        const LANDMARKS = {
            NOSE: 0,
            LEFT_EYE: 2, RIGHT_EYE: 5,
            LEFT_EAR: 7, RIGHT_EAR: 8,
            LEFT_SHOULDER: 11, RIGHT_SHOULDER: 12,
            LEFT_ELBOW: 13, RIGHT_ELBOW: 14,
            LEFT_WRIST: 15, RIGHT_WRIST: 16,
            LEFT_HIP: 23, RIGHT_HIP: 24,
            LEFT_KNEE: 25, RIGHT_KNEE: 26,
            LEFT_ANKLE: 27, RIGHT_ANKLE: 28
        };

        // ==============================================
        // INITIALIZATION
        // ==============================================

        // Create animated background
        function createBackground() {
            const bg = document.getElementById('bgAnimation');
            for (let i = 0; i < 50; i++) {
                const particle = document.createElement('div');
                particle.className = 'bg-particle';
                const size = Math.random() * 100 + 20;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                particle.style.left = `${Math.random() * 100}%`;
                particle.style.top = `${Math.random() * 100}%`;
                particle.style.background = `linear-gradient(135deg, 
                    hsl(${Math.random() * 360}, 70%, 60%), 
                    hsl(${Math.random() * 360}, 70%, 60%))`;
                particle.style.animationDuration = `${Math.random() * 30 + 20}s`;
                particle.style.animationDelay = `${Math.random() * 5}s`;
                bg.appendChild(particle);
            }
        }

        async function initializePoseDetection() {
            try {
                updateStatus('Loading AI Biomechanical Analysis Model...');
                
                pose = new Pose({
                    locateFile: (file) => {
                        return `https://cdn.jsdelivr.net/npm/@mediapipe/pose/${file}`;
                    }
                });
                
                pose.setOptions({
                    modelComplexity: 1,
                    smoothLandmarks: true,
                    enableSegmentation: false,
                    smoothSegmentation: false,
                    minDetectionConfidence: 0.6,
                    minTrackingConfidence: 0.6
                });
                
                pose.onResults(onResults);
                
                updateStatus('AI Model Loaded Successfully');
                return true;
            } catch (error) {
                console.error('Error initializing pose detection:', error);
                updateStatus('Error loading AI model');
                return false;
            }
        }

        async function initializeCamera() {
            try {
                video = document.getElementById('video');
                canvas = document.getElementById('canvas');
                ctx = canvas.getContext('2d');
                
                const stream = await navigator.mediaDevices.getUserMedia({
                    video: {
                        width: { ideal: 1280 },
                        height: { ideal: 720 },
                        facingMode: 'user'
                    }
                });
                
                video.srcObject = stream;
                
                await new Promise((resolve) => {
                    video.onloadedmetadata = () => {
                        canvas.width = video.videoWidth;
                        canvas.height = video.videoHeight;
                        resolve();
                    };
                });
                
                return true;
            } catch (error) {
                console.error('Error accessing camera:', error);
                updateStatus('Camera access required - Please allow permissions');
                return false;
            }
        }

        // ==============================================
        // EXERCISE MANAGEMENT
        // ==============================================

        function setupExerciseSelection() {
            const exerciseButtons = document.querySelectorAll('.exercise-btn');
            exerciseButtons.forEach(btn => {
                btn.addEventListener('click', () => {
                    // Remove active class from all buttons
                    exerciseButtons.forEach(b => b.classList.remove('active'));
                    // Add active class to clicked button
                    btn.classList.add('active');
                    // Change exercise
                    currentExercise = btn.dataset.exercise;
                    changeExercise(currentExercise);
                });
            });
        }

        function changeExercise(exercise) {
            const ex = EXERCISES[exercise];
            
            // Update UI
            document.getElementById('current-exercise-badge').innerHTML = 
                `<i class="${ex.icon}"></i><span>${ex.name}</span>`;
            document.getElementById('current-exercise-badge').style.background = ex.color;
            
            document.getElementById('exercise-info-icon').innerHTML = `<i class="${ex.icon}"></i>`;
            document.getElementById('exercise-info-icon').style.background = ex.color;
            document.getElementById('exercise-title').textContent = ex.name;
            document.getElementById('exercise-description').textContent = ex.description;
            
            // Update angle requirements
            const angleContainer = document.getElementById('angle-requirements');
            angleContainer.innerHTML = '';
            
            ex.angles.forEach(angle => {
                const div = document.createElement('div');
                div.className = 'angle-req';
                div.innerHTML = `
                    <div class="angle-name">${angle.name}</div>
                    <div class="angle-range">${angle.down ? `Down: ≤ ${angle.down}° • Up: ≥ ${angle.up}°` : `Min: ≥ ${angle.min}°`}</div>
                `;
                angleContainer.appendChild(div);
            });
            
            // Update angle cards
            updateAngleCards();
            
            // Reset counters
            resetCounter();
            updateStatus(`Ready for ${ex.name} - Position yourself in frame`);
        }

        function updateAngleCards() {
            const container = document.getElementById('angle-cards');
            const ex = EXERCISES[currentExercise];
            
            container.innerHTML = '';
            
            ex.angles.forEach(angle => {
                const card = document.createElement('div');
                card.className = 'angle-card';
                card.id = `angle-${angle.key}`;
                card.innerHTML = `
                    <div class="angle-info">
                        <div class="angle-icon">📐</div>
                        <div class="angle-name">${angle.name}</div>
                    </div>
                    <div class="angle-value" id="value-${angle.key}">--°</div>
                `;
                container.appendChild(card);
            });
        }

        // ==============================================
        // POSE PROCESSING
        // ==============================================

        function onResults(results) {
            if (!isRunning || !ctx) return;
            
            // Clear canvas
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Draw video frame
            ctx.save();
            ctx.scale(-1, 1);
            ctx.translate(-canvas.width, 0);
            ctx.drawImage(results.image, 0, 0, canvas.width, canvas.height);
            ctx.restore();
            
            if (results.poseLandmarks) {
                bodyDetected = true;
                
                // Draw skeleton with small points
                drawSkeleton(results.poseLandmarks);
                
                // Calculate angles based on current exercise
                const angles = calculateExerciseAngles(results.poseLandmarks);
                
                // Analyze form
                const analysis = analyzeExerciseForm(angles);
                
                // Update UI
                updateAngleDisplays(angles, analysis.errors);
                updateFormScore(analysis.errors.length);
                
                // Update repetition counting
                updateRepetition(angles, analysis.errors);
                
                updateStatus('Real-time Analysis Active');
                document.getElementById('status-dot').classList.add('active');
            } else {
                bodyDetected = false;
                updateStatus('Position yourself in frame');
                document.getElementById('status-dot').classList.remove('active');
            }
        }

        function drawSkeleton(landmarks) {
            if (!landmarks) return;
            
            // Draw connections
            drawConnections(landmarks);
            
            // Draw very small joint points (2-3px)
            const keyJoints = [
                LANDMARKS.LEFT_EYE, LANDMARKS.RIGHT_EYE,
                LANDMARKS.LEFT_SHOULDER, LANDMARKS.RIGHT_SHOULDER,
                LANDMARKS.LEFT_ELBOW, LANDMARKS.RIGHT_ELBOW,
                LANDMARKS.LEFT_WRIST, LANDMARKS.RIGHT_WRIST,
                LANDMARKS.LEFT_HIP, LANDMARKS.RIGHT_HIP,
                LANDMARKS.LEFT_KNEE, LANDMARKS.RIGHT_KNEE,
                LANDMARKS.LEFT_ANKLE, LANDMARKS.RIGHT_ANKLE
            ];
            
            keyJoints.forEach(jointIndex => {
                const landmark = landmarks[jointIndex];
                if (landmark && landmark.visibility > 0.4) {
                    const x = canvas.width - (landmark.x * canvas.width);
                    const y = landmark.y * canvas.height;
                    
                    // Small green point by default
                    let color = '#00FF88';
                    let size = 3;
                    
                    // Color based on error state
                    if (errorState[jointIndex]) {
                        color = '#FF4757';
                        size = 4; // Slightly larger for errors
                    }
                    
                    // Draw point
                    ctx.beginPath();
                    ctx.arc(x, y, size, 0, 2 * Math.PI);
                    ctx.fillStyle = color;
                    ctx.fill();
                    
                    // Subtle glow
                    ctx.beginPath();
                    ctx.arc(x, y, size + 2, 0, 2 * Math.PI);
                    ctx.strokeStyle = color + '60';
                    ctx.lineWidth = 1;
                    ctx.stroke();
                }
            });
        }

        function drawConnections(landmarks) {
            if (!landmarks) return;
            
            const connections = [
                [LANDMARKS.LEFT_SHOULDER, LANDMARKS.RIGHT_SHOULDER],
                [LANDMARKS.LEFT_SHOULDER, LANDMARKS.LEFT_ELBOW],
                [LANDMARKS.LEFT_ELBOW, LANDMARKS.LEFT_WRIST],
                [LANDMARKS.RIGHT_SHOULDER, LANDMARKS.RIGHT_ELBOW],
                [LANDMARKS.RIGHT_ELBOW, LANDMARKS.RIGHT_WRIST],
                [LANDMARKS.LEFT_SHOULDER, LANDMARKS.LEFT_HIP],
                [LANDMARKS.RIGHT_SHOULDER, LANDMARKS.RIGHT_HIP],
                [LANDMARKS.LEFT_HIP, LANDMARKS.RIGHT_HIP],
                [LANDMARKS.LEFT_HIP, LANDMARKS.LEFT_KNEE],
                [LANDMARKS.LEFT_KNEE, LANDMARKS.LEFT_ANKLE],
                [LANDMARKS.RIGHT_HIP, LANDMARKS.RIGHT_KNEE],
                [LANDMARKS.RIGHT_KNEE, LANDMARKS.RIGHT_ANKLE]
            ];
            
            ctx.strokeStyle = 'rgba(0, 212, 255, 0.6)';
            ctx.lineWidth = 2;
            ctx.lineCap = 'round';
            
            connections.forEach(([start, end]) => {
                const startLandmark = landmarks[start];
                const endLandmark = landmarks[end];
                
                if (startLandmark && endLandmark && 
                    startLandmark.visibility > 0.4 && 
                    endLandmark.visibility > 0.4) {
                    
                    const startX = canvas.width - (startLandmark.x * canvas.width);
                    const startY = startLandmark.y * canvas.height;
                    const endX = canvas.width - (endLandmark.x * canvas.width);
                    const endY = endLandmark.y * canvas.height;
                    
                    ctx.beginPath();
                    ctx.moveTo(startX, startY);
                    ctx.lineTo(endX, endY);
                    ctx.stroke();
                }
            });
        }

        // ==============================================
        // EXERCISE-SPECIFIC ANGLE CALCULATIONS
        // ==============================================

        function calculateExerciseAngles(landmarks) {
            const angles = {};
            const ex = EXERCISES[currentExercise];
            
            ex.angles.forEach(angle => {
                const [p1, p2, p3] = angle.landmarks;
                const pointA = getLandmarkPoint(p1, 'left', landmarks);
                const pointB = getLandmarkPoint(p2, 'left', landmarks);
                const pointC = getLandmarkPoint(p3, 'left', landmarks);
                
                if (pointA && pointB && pointC) {
                    angles[angle.key] = calculateAngle(pointA, pointB, pointC);
                } else {
                    angles[angle.key] = null;
                }
            });
            
            return angles;
        }

        function getLandmarkPoint(landmarkName, side, landmarks) {
            let landmarkIndex;
            
            switch(landmarkName) {
                case 'shoulder':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_SHOULDER : LANDMARKS.RIGHT_SHOULDER;
                    break;
                case 'elbow':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_ELBOW : LANDMARKS.RIGHT_ELBOW;
                    break;
                case 'wrist':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_WRIST : LANDMARKS.RIGHT_WRIST;
                    break;
                case 'hip':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_HIP : LANDMARKS.RIGHT_HIP;
                    break;
                case 'knee':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_KNEE : LANDMARKS.RIGHT_KNEE;
                    break;
                case 'ankle':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_ANKLE : LANDMARKS.RIGHT_ANKLE;
                    break;
                case 'ear':
                    landmarkIndex = side === 'left' ? LANDMARKS.LEFT_EAR : LANDMARKS.RIGHT_EAR;
                    break;
                default:
                    return null;
            }
            
            const landmark = landmarks[landmarkIndex];
            if (landmark && landmark.visibility > 0.4) {
                return {
                    x: landmark.x * canvas.width,
                    y: landmark.y * canvas.height
                };
            }
            
            return null;
        }

        function calculateAngle(A, B, C) {
            const AB = Math.sqrt(Math.pow(B.x - A.x, 2) + Math.pow(B.y - A.y, 2));
            const BC = Math.sqrt(Math.pow(B.x - C.x, 2) + Math.pow(B.y - C.y, 2));
            const AC = Math.sqrt(Math.pow(C.x - A.x, 2) + Math.pow(C.y - A.y, 2));
            
            if (AB === 0 || BC === 0) return 0;
            
            const angle = Math.acos(
                (Math.pow(AB, 2) + Math.pow(BC, 2) - Math.pow(AC, 2)) / (2 * AB * BC)
            );
            
            return Math.round(angle * (180 / Math.PI));
        }

        // ==============================================
        // FORM ANALYSIS
        // ==============================================

        function analyzeExerciseForm(angles) {
            const ex = EXERCISES[currentExercise];
            const errors = [];
            let feedback = 'Perfect Form!';
            
            // Reset error state
            errorState = {};
            
            // Check each angle requirement
            ex.angles.forEach(angle => {
                const value = angles[angle.key];
                if (value === null) return;
                
                if (angle.down && angle.up) {
                    // Two-way threshold (like push-ups)
                    if (value < angle.down - 10) {
                        errors.push(`${angle.name} too deep`);
                        markErrorJoint(angle.landmarks[1]);
                    } else if (value < angle.down && value > 70) {
                        // In range
                    } else if (value > angle.up) {
                        // Good extension
                    } else if (value > angle.up - 20) {
                        // Almost there
                        errors.push(`${angle.name} incomplete`);
                        markErrorJoint(angle.landmarks[1]);
                    }
                } else if (angle.min) {
                    // One-way threshold (minimum value)
                    if (value < angle.min - 10) {
                        errors.push(`${angle.name} needs improvement`);
                        markErrorJoint(angle.landmarks[1]);
                    }
                }
            });
            
            // Generate feedback
            if (errors.length > 0) {
                feedback = errors[0];
            } else {
                feedback = getExerciseSpecificFeedback(angles);
            }
            
            return { errors, feedback };
        }

        function markErrorJoint(landmarkName) {
            let landmarkIndex;
            
            switch(landmarkName) {
                case 'elbow': landmarkIndex = LANDMARKS.LEFT_ELBOW; break;
                case 'hip': landmarkIndex = LANDMARKS.LEFT_HIP; break;
                case 'knee': landmarkIndex = LANDMARKS.LEFT_KNEE; break;
                case 'shoulder': landmarkIndex = LANDMARKS.LEFT_SHOULDER; break;
                default: return;
            }
            
            errorState[landmarkIndex] = true;
        }

        function getExerciseSpecificFeedback(angles) {
            const ex = EXERCISES[currentExercise];
            
            switch(currentExercise) {
                case 'pushup':
                    if (angles.elbow < 90) return 'Perfect down position! Push up';
                    if (angles.elbow > 160) return 'Perfect form! Ready for next rep';
                    return 'Good form!';
                    
                case 'squat':
                    if (angles.knee < 100) return 'Perfect squat depth! Rise up';
                    if (angles.knee > 160) return 'Stand tall! Ready for next rep';
                    return 'Good squat form!';
                    
                case 'lunge':
                    if (angles.frontKnee < 100) return 'Perfect lunge depth! Push back';
                    return 'Good lunge form!';
                    
                case 'situp':
                    if (angles.hipAngle < 90) return 'Perfect sit-up! Lower with control';
                    if (angles.hipAngle > 160) return 'Ready position! Curl up';
                    return 'Good core engagement!';
                    
                case 'shoulderpress':
                    if (angles.pressElbow > 160) return 'Full extension! Lower with control';
                    if (angles.pressElbow < 100) return 'Perfect start position! Press up';
                    return 'Good shoulder press form!';
                    
                default:
                    return 'Maintain good form!';
            }
        }

        // ==============================================
        // REPETITION COUNTING
        // ==============================================

        let repState = { inRep: false, wasCorrect: false, startPhase: null };
        
        function updateRepetition(angles, errors) {
            const ex = EXERCISES[currentExercise];
            const mainAngle = ex.angles[0]; // First angle is usually the main one
            
            if (!angles[mainAngle.key]) return;
            
            const value = angles[mainAngle.key];
            const hasErrors = errors.length > 0;
            
            // Determine current phase
            let currentPhase;
            if (mainAngle.down && mainAngle.up) {
                if (value <= mainAngle.down) {
                    currentPhase = 'down';
                } else if (value >= mainAngle.up) {
                    currentPhase = 'up';
                } else {
                    currentPhase = 'transition';
                }
            }
            
            // Repetition logic
            if (!repState.inRep && currentPhase === 'down' && !hasErrors) {
                // Start of a potential rep
                repState.inRep = true;
                repState.wasCorrect = true;
                repState.startPhase = 'down';
            } else if (repState.inRep && repState.startPhase === 'down' && 
                      currentPhase === 'up' && !hasErrors && repState.wasCorrect) {
                // Successful completion of a rep
                repCount++;
                updateRepCount();
                repState.inRep = false;
                repState.wasCorrect = false;
            } else if (repState.inRep && hasErrors) {
                // Error during rep
                repState.wasCorrect = false;
            }
        }

        // ==============================================
        // UI UPDATES
        // ==============================================

        function updateStatus(message) {
            document.getElementById('status-text').textContent = message;
        }

        function updateAngleDisplays(angles, errors) {
            const ex = EXERCISES[currentExercise];
            
            ex.angles.forEach(angle => {
                const value = angles[angle.key];
                const card = document.getElementById(`angle-${angle.key}`);
                const valueElement = document.getElementById(`value-${angle.key}`);
                
                if (value !== null) {
                    valueElement.textContent = `${value}°`;
                    
                    // Remove all classes
                    card.className = 'angle-card';
                    valueElement.className = 'angle-value';
                    
                    // Determine status
                    let status = 'correct';
                    const hasError = errors.some(err => err.includes(angle.name));
                    
                    if (hasError) {
                        status = 'error';
                    } else if (angle.down && angle.up) {
                        if (value >= angle.up) {
                            status = 'correct';
                        } else if (value <= angle.down) {
                            status = 'correct';
                        } else {
                            status = 'warning';
                        }
                    } else if (angle.min) {
                        if (value >= angle.min) {
                            status = 'correct';
                        } else if (value >= angle.min - 10) {
                            status = 'warning';
                        } else {
                            status = 'error';
                        }
                    }
                    
                    // Add appropriate classes
                    card.classList.add(status);
                    valueElement.classList.add(status);
                } else {
                    valueElement.textContent = '--°';
                    card.className = 'angle-card';
                    valueElement.className = 'angle-value';
                }
            });
            
            // Update feedback
            const feedback = errors.length > 0 ? errors[0] : 'Perfect Form!';
            document.getElementById('feedback-text').textContent = feedback;
        }

        function updateFormScore(errorCount) {
            formScore = Math.max(0, 100 - (errorCount * 25));
            document.getElementById('form-score').textContent = `${formScore}%`;
        }

        function updateRepCount() {
            const repElement = document.getElementById('rep-count');
            repElement.textContent = repCount;
            
            // Animation
            repElement.style.transform = 'scale(1.2)';
            setTimeout(() => {
                repElement.style.transform = 'scale(1)';
            }, 300);
        }

        function resetCounter() {
            repCount = 0;
            formScore = 100;
            repState = { inRep: false, wasCorrect: false, startPhase: null };
            
            updateRepCount();
            document.getElementById('form-score').textContent = '100%';
            document.getElementById('feedback-text').textContent = 'Ready to start!';
        }

        // ==============================================
        // CONTROLS
        // ==============================================

        async function startAnalysis() {
            if (isRunning) {
                stopAnalysis();
                return;
            }
            
            isRunning = true;
            const startBtn = document.getElementById('start-btn');
            startBtn.innerHTML = '<i class="fas fa-pause"></i><span>Pause Analysis</span>';
            
            updateStatus('Starting real-time analysis...');
            document.getElementById('status-dot').classList.add('active');
            
            // Start processing loop
            processFrame();
        }

        function stopAnalysis() {
            isRunning = false;
            const startBtn = document.getElementById('start-btn');
            startBtn.innerHTML = '<i class="fas fa-play"></i><span>Start Analysis</span>';
            updateStatus('Analysis Paused');
            document.getElementById('status-dot').classList.remove('active');
        }

        // ==============================================
        // MAIN INITIALIZATION
        // ==============================================

        async function initializeApp() {
            try {
                // Create animated background
                createBackground();
                
                // Setup exercise selection
                setupExerciseSelection();
                
                // Initialize camera
                const cameraSuccess = await initializeCamera();
                if (!cameraSuccess) throw new Error('Camera initialization failed');
                
                // Initialize AI model
                const modelSuccess = await initializePoseDetection();
                if (!modelSuccess) throw new Error('AI model initialization failed');
                
                // Setup controls
                document.getElementById('start-btn').addEventListener('click', startAnalysis);
                document.getElementById('reset-btn').addEventListener('click', resetCounter);
                
                // Hide loading screen
                setTimeout(() => {
                    document.getElementById('loading').style.opacity = '0';
                    setTimeout(() => {
                        document.getElementById('loading').style.display = 'none';
                    }, 500);
                }, 2000);
                
                updateStatus('System Ready - Select an Exercise');
                
            } catch (error) {
                console.error('Initialization error:', error);
                
                document.getElementById('loading').innerHTML = `
                    <div class="loading-content">
                        <div style="color: #ff4757; font-size: 3rem; margin-bottom: 20px;">⚠️</div>
                        <h2>Setup Required</h2>
                        <p style="color: var(--text-secondary); margin-bottom: 30px; line-height: 1.6;">
                            ${error.message}<br><br>
                            <strong>Please ensure:</strong><br>
                            1. Camera permissions are allowed<br>
                            2. You're using Chrome/Edge/Firefox<br>
                            3. Good internet connection<br>
                            4. Webcam is properly connected
                        </p>
                        <button onclick="location.reload()" style="
                            padding: 15px 30px;
                            background: var(--theme-primary);
                            color: white;
                            border: none;
                            border-radius: 15px;
                            font-size: 1rem;
                            font-weight: 600;
                            cursor: pointer;
                            margin-top: 20px;
                        ">
                            <i class="fas fa-redo"></i> Try Again
                        </button>
                    </div>
                `;
            }
        }

        // Frame processing function
        function processFrame() {
            if (!isRunning || !pose || video.readyState !== 4) return;
            
            pose.send({image: video})
                .then(() => {
                    if (isRunning) {
                        setTimeout(processFrame, 100); // ~10 FPS
                    }
                })
                .catch(error => {
                    console.error('Frame processing error:', error);
                    if (isRunning) {
                        setTimeout(processFrame, 1000);
                    }
                });
        }

        // Start application
        window.addEventListener('DOMContentLoaded', initializeApp);
    </script>
</body>
</html>
