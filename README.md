CamRPS

A browser-based Rock-Paper-Scissors web game powered by real-time webcam hand-gesture classification via TensorFlow.js, running 100% client-side with zero backend server latency.
Live Demo: camrps.dev

Features

• Client-Side Computer Vision: Classifies live desktop webcam frames into Rock, Paper, or Scissors directly in the browser using a trained TensorFlow.js image classification model.
• Flexible Match Modes: Supports Best of 3, Best of 5, and Endless (∞) game modes with live round and score tracking.
• Built-In Onboarding: Includes an interactive tutorial mode and lighting/camera-distance guidance for reliable gesture detection.

Project Structure

• index.html — Main game interface, tutorial modal, and webcam canvas layout
• style.css — Responsive styling and custom typography (fonts/)
• game.js — Webcam stream handling, TensorFlow.js inference loop, and game state logic
• CNAME — Custom domain configuration for GitHub Pages (camrps.dev)

Tech Stack

• Machine Learning: TensorFlow.js
• Frontend: JavaScript (ES6+), HTML5, CSS3, WebRTC (getUserMedia API)
