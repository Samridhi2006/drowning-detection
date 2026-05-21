# 🏊 Drowning Detection System

## AI-Powered Real-Time Swimming Safety Monitor

An advanced web application that uses TensorFlow.js and Teachable Machine to detect potential drowning emergencies in real-time through webcam monitoring.

---

## ✨ Key Features

- **🤖 AI-Powered Detection**: Uses machine learning for real-time image classification
- **📹 Live Webcam Monitoring**: 400x400px real-time video feed with mirror effect
- **🚨 Emergency Alert System**: Automatic alerts when drowning is detected (>70% confidence)
- **💎 Professional UI/UX**: Modern, responsive design with smooth animations
- **⏱️ Monitoring Timer**: Live tracking of monitoring duration
- **📊 Real-Time Predictions**: Visual confidence scores with color-coded indicators
- **🎨 Dynamic Styling**: Emergency (red), Safe (green), Neutral (gray) classifications

---

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Edge, or Firefox recommended)
- Webcam access
- Python 3.x (for local server)

### Installation & Running

1. **Navigate to project directory:**
   ```bash
   cd d:\Hackhaton
   ```

2. **Start local server:**
   ```bash
   python -m http.server 8000
   ```

3. **Open in browser:**
   ```
   http://localhost:8000/swim.html
   ```

4. **Start detection:**
   - Click "🚀 Start Detection" button
   - Allow webcam access when prompted
   - System will begin monitoring automatically

---

## 🎯 How It Works

1. **Model Loading**: Loads pre-trained Teachable Machine model from local directory
2. **Webcam Initialization**: Requests camera access and displays live feed
3. **Real-Time Analysis**: Continuously analyzes video frames using TensorFlow.js
4. **Classification**: Predicts safety status with confidence percentages
5. **Alert Triggering**: Shows emergency alert when danger detected above threshold

---

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **AI/ML**: TensorFlow.js, Teachable Machine
- **Design**: Custom CSS with gradients, animations, and modern effects
- **Architecture**: Client-side real-time inference

---

## 📁 Project Structure

```
Hackhaton/
├── swim.html                          # Main application file
├── tm-my-image-model (1)/            # Teachable Machine model
│   ├── model.json                     # Model architecture
│   ├── metadata.json                  # Model metadata
│   └── weights.bin                    # Model weights
└── README.md                          # Documentation
```

---

## 🎨 UI/UX Features

### Visual Design
- **Dark gradient background** with animated radial effects
- **Glass-morphism container** with backdrop blur
- **Animated gradient border** on top of container
- **Floating title animation** for professional look
- **Live badge** on webcam feed with pulse effect

### Interactive Elements
- **Enhanced button** with hover effects and ripple animation
- **Pulsing emergency alerts** with slide-in animation
- **Color-coded predictions** with smooth transitions
- **Monitoring timer** displaying active tracking duration

### Responsive Design
- Mobile-friendly layout
- Adaptive sizing for different screen sizes
- Optimized for tablets and desktops

---

## ⚙️ Configuration

### Model Path
Update the model path in `swim.html` if needed:
```javascript
const URL = "./tm-my-image-model (1)/";
```

### Alert Threshold
Modify the confidence threshold (default: 70%):
```javascript
if (isEmergency && probability > 0.7) {
    // Trigger emergency alert
}
```

### Webcam Size
Adjust webcam dimensions:
```javascript
webcam = new tmImage.Webcam(400, 400, flip);
```

---

## 🏆 Hackathon Highlights

### Innovation
- Real-time AI detection for life-saving applications
- Combines modern web technologies with machine learning
- Accessible solution requiring only a webcam

### Impact
- Potential to prevent drowning accidents
- Can be deployed in pools, beaches, and water parks
- Scalable for multiple camera monitoring

### Technical Excellence
- Clean, maintainable code structure
- Professional UI/UX design
- Comprehensive error handling
- Browser compatibility

---

## 🔐 Privacy & Security

- **Client-side processing**: All analysis happens in the browser
- **No data transmission**: Video feed is not sent to any server
- **Local model**: AI model runs entirely on user's device
- **No storage**: No video or images are saved

---

## 🐛 Troubleshooting

### Camera Not Working
- Ensure browser has camera permissions
- Check if camera is being used by another application
- Try refreshing the page

### Model Loading Errors
- Verify model files exist in correct directory
- Check browser console for specific error messages
- Ensure local server is running

### Performance Issues
- Close other applications using camera
- Try using a different browser
- Check system resources (CPU/RAM)

---

## 📈 Future Enhancements

- [ ] Multiple camera support
- [ ] Alert notifications (email/SMS)
- [ ] Video recording of emergencies
- [ ] Advanced analytics dashboard
- [ ] Mobile app version
- [ ] Integration with emergency services

---

## 👨‍💻 Development

Built with ❤️ for safety and innovation

### Browser Support
- ✅ Chrome 90+
- ✅ Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+ (partial)

---

## 📄 License

This project is created for hackathon purposes.

---

## 🙏 Acknowledgments

- **TensorFlow.js** - Machine learning framework
- **Teachable Machine** - Easy model training platform
- **Google** - For amazing ML tools

---

## 📞 Support

For issues or questions during the hackathon, check:
1. Browser console for error messages
2. Camera permissions in browser settings
3. Model files are in correct location
4. Local server is running properly

---

**⚡ Made for Hackathon 2025 - Saving Lives Through Technology**
