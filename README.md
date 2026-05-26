# MoodChanger
Hepls you feel confident
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mood Booster Cam</title>
    <script defer src="https://cdn.jsdelivr.net/npm/@vladmandic/face-api/dist/face-api.js"></script>
    <style>
        body {
            margin: 0;
            padding: 0;
            width: 100vw;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: #111;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }

        #video-container {
            position: relative;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        #overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.6);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            opacity: 0;
            transition: opacity 1s ease-in-out;
            pointer-events: none;
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
        }

        #overlay.show {
            opacity: 1;
            pointer-events: auto;
        }

        #quote {
            font-size: 2.5rem;
            font-weight: bold;
            margin-bottom: 20px;
            max-width: 800px;
        }

        #status {
            position: absolute;
            top: 20px;
            color: rgba(255, 255, 255, 0.7);
            font-size: 1.2rem;
            background: rgba(0,0,0,0.5);
            padding: 10px 20px;
            border-radius: 20px;
        }
    </style>
</head>
<body>

    <div id="video-container">
        <div id="status">Loading AI Models...</div>
        <video id="webcam" autoplay muted playsinline></video>
        <div id="overlay">
            <div id="quote">Analyzing your vibe...</div>
        </div>
    </div>

    <script>
        const video = document.getElementById('webcam');
        const overlay = document.getElementById('overlay');
        const quoteText = document.getElementById('quote');
        const statusText = document.getElementById('status');

        // Motivational quotes based on detected mood
        const motivationMap = {
            sad: [
                "Tough times don't last, but tough people do. Keep your head up!",
                "Every cloud has a silver lining. Your smile is waiting to break through.",
                "It’s okay to have off days. Be gentle with yourself today."
            ],
            angry: [
                "Take a deep breath. Inhale calm, exhale the stress. You are in control.",
                "Don't let a temporary moment steal your permanent peace.",
                "Channels that fire into focus. You've got incredible strength."
            ],
            fearful: [
                "Courage is not the absence of fear, but the triumph over it.",
                "You are much stronger than whatever is making you anxious right now.",
                "Take it one step at a time. You can handle this."
            ],
            happy: [
                "Your positive energy is contagious! Keep shining brightly.",
                "Love the energy! Go out there and conquer your goals today.",
                "Success looks good on you. Keep that beautiful smile going!"
            ],
            neutral: [
                "A peaceful mind is a powerful mind. You are ready for anything.",
                "Stay focused, stay grounded, and make today count.",
                "Great balance. You have the perfect mindset to get things done today."
            ]
        };

        // 1. Load the AI models required for expression recognition
        async function loadModels() {
            const MODEL_URL = 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/model/';
            statusText.innerText = "Loading facial recognition models...";
            
            await faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL);
            await faceapi.nets.faceExpressionNet.loadFromUri(MODEL_URL);
            
            statusText.innerText = "Models loaded. Starting camera...";
            startVideo();
        }

        // 2. Request camera permissions and start streaming
        function startVideo() {
            navigator.mediaDevices.getUserMedia({ video: {} })
                .then(stream => {
                    video.srcObject = stream;
                    statusText.innerText = "Camera active. Scanning face...";
                    
                    // Wait 4 seconds to look at the user, then analyze
                    setTimeout(analyzeMood, 4000);
                })
                .catch(err => {
                    console.error("Error accessing webcam: ", err);
                    statusText.innerText = "Camera access denied or unavailable.";
                });
        }

        // 3. Analyze facial expression and display the quote
        async function analyzeMood() {
            statusText.innerText = "Processing vibe...";
            
            // Detect face and expressions
            const detections = await faceapi.detectSingleFace(video, new faceapi.TinyFaceDetectorOptions()).withFaceExpressions();
            
            let detectedMood = 'neutral'; // Default fallback
            
            if (detections && detections.expressions) {
                // Find the expression with the highest confidence score
                const expressions = detections.expressions;
                const highestExpression = Object.keys(expressions).reduce((a, b) => expressions[a] > expressions[b] ? a : b);
                
                // Map library outcomes to our specific quote categories
                if (motivationMap[highestExpression]) {
                    detectedMood = highestExpression;
                }
                console.log("Detected Mood:", detectedMood, expressions);
            } else {
                console.log("No face detected, defaulting to neutral.");
            }

            // Pick a random quote from the matching mood array
            const quotes = motivationMap[detectedMood];
            const randomQuote = quotes[Math.floor(Math.random() * quotes.length)];

            // Hide the status banner and fade in the quote overlay
            statusText.style.display = 'none';
            quoteText.innerText = randomQuote;
            overlay.classList.add('show');
        }

        // Start the application when the page loads
        window.addEventListener('DOMContentLoaded', loadModels);
    </script>
</body>
</html>
