# 🎓 Study Buddy - Jetpack Compose Edition

**📱 Modern Android App | ICE Task 5 | PROG7314**

---

## 👨‍💻 Developer Information

**Name:** Liyakhanya Kitsili  
**Student Number:** ST10279731  
**Course:** Content Programming 3D - PROG7314  
**Technology:** Jetpack Compose + Material You  
**Submission Date:** August 2025  

---

## 🚀 App Overview

**Study Buddy** is a beautifully designed two-screen Android application built entirely with **Jetpack Compose**! The app demonstrates modern Android development practices with smooth animations and Material You design.

### ✨ **What It Does:**
- 🎨 **Beautiful Splash Screen** with animations
- 👤 **Personalized Welcome** with user's name  
- 🎯 **Modern UI** with Material 3 components
- ⚡ **Smooth Transitions** between screens

---

## 🏗️ Architecture & Tech Stack

### 🛠️ **Built With:**
| Technology | Purpose | Icon |
|------------|---------|------|
| **Jetpack Compose** | Modern Declarative UI | 📱 |
| **Material You** | Dynamic Color System | 🎨 |
| **Compose Navigation** | Screen Management | 🧭 |
| **Coroutines** | Asynchronous Operations | ⚡ |
| **Animation APIs** | Smooth Transitions | ✨ |

### 📁 **Project Structure:**
```
📦 StudyBuddy/
├── 🎨 MainActivity.kt          # App entry point & navigation
├── 🌟 SplashScreen.kt         # Animated splash screen
├── 🏠 MainScreen.kt           # Welcome & user input screen
├── 🎭 Theme.kt                # Material You theme
└── 📄 AndroidManifest.xml    # App configuration
```

---

## 🎯 Features Implemented

### ✅ **Splash Screen Requirements:**
- 🎨 **Custom Color Palette** - Material You dynamic colors
- 📏 **Large Typography** - DisplaySmall & DisplayLarge styles
- 🎯 **Centered Content** - Perfect visual balance with animations
- ⏱️ **3-Second Timer** - Automatic navigation to main screen

### ✅ **Main Screen Features:**
- 👤 **Name Input Field** - Material Design TextField with icons
- 🎉 **Personalized Welcome** - Dynamic welcome messages
- 🎨 **Colorful Styling** - Bold username in welcome message
- ✨ **Smooth Animations** - Elevation and state transitions

### ✅ **Technical Excellence:**
- 🔄 **Proper Activity Sequencing** - Splash → Main flow
- 🧭 **Compose Navigation** - Type-safe screen management
- 🎯 **Focus Management** - Auto-focus on input field
- ♿ **Accessibility** - Proper content descriptions

---

## 🎨 UI/UX Design

### **Splash Screen Design:**
```kotlin
🎓 Animated Emoji (Scale + Fade)
📱 "Study Buddy" Title (DisplaySmall)
💫 "Your Personal Study Companion" Subtitle
⏳ Circular Progress Indicator
👨‍💻 "By Liyakhanya Kitsili" Credit
```

### **Main Screen Design:**
```kotlin
👋 Welcome Header
📝 Input Card with:
   • Person Icon
   • Clear Text Button
   • Get Welcome & Clear Buttons
🎉 Welcome Message Card (Animated)
✨ Features Preview Section
```

---

## 🚀 Installation & Setup

### **Prerequisites:**
- 📱 Android Studio Hedgehog or later
- 📊 Android SDK 34+
- 📦 Kotlin 1.9.0+

### **Build Instructions:**
```bash
# 1. Clone the repository
git clone https://github.com/your-username/study-buddy.git

# 2. Open in Android Studio
# 3. Build and run on emulator or device
# 4. Enjoy the beautiful animations! 🎉
```

### **Running the App:**
1. **Splash Screen** appears first (3 seconds) ✨
2. **Automatic transition** to Main Screen 🔄
3. **Enter your name** in the beautiful input field 👤
4. **Tap "Get Welcome"** for personalized message 🎉
5. **Watch animations** and enjoy the experience! 🚀

---

## 🎥 Demo & Presentation

### **Live Demo Features to Highlight:**
- ✨ **Splash Screen Animations** - Scale and fade effects
- 🎯 **Auto-focus** on name input field
- 🎨 **Material You** dynamic colors
- ⚡ **Smooth transitions** between UI states
- 📱 **Responsive design** on different screen sizes

### **Code Highlights:**
```kotlin
// Beautiful splash screen animation
val scale = remember { Animatable(0.8f) }
val alpha = remember { Animatable(0f) }

// Material You dynamic colors
MaterialTheme(colorScheme = colorScheme) {
    // Your beautiful UI
}

// Compose Navigation
NavHost(navController, startDestination = "splash") {
    composable("splash") { SplashScreen() }
    composable("main") { MainScreen() }
}
```

---

## 📊 Technical Implementation

### **Key Components:**

#### 🎭 **SplashScreen.kt:**
- **Animations:** Scale from 0.8f to 1.0f with spring physics
- **Timing:** 3-second delay with LaunchedEffect
- **Navigation:** Clean transition to main screen

#### 🏠 **MainScreen.kt:**
- **State Management:** remember mutableStateOf for UI state
- **Focus Management:** FocusRequester for better UX
- **TextField:** Material Design with leading/trailing icons

#### 🎨 **Theme.kt:**
- **Material You:** Dynamic color support for Android 12+
- **Dark/Light Theme:** Automatic system theme detection
- **Custom Colors:** Beautiful color scheme definitions

---

## ✅ Requirements Checklist

### **Mandatory Requirements:**
- [x] **Splash Screen Activity** with custom styling 🎨
- [x] **3-Second Timer** for automatic navigation ⏱️
- [x] **Name Input Field** with personalized welcome 👤
- [x] **Bold & Colorful** welcome message 🎉
- [x] **Proper Manifest** configuration for activity sequencing 📄

### **Bonus Achievements:**
- [x] **Jetpack Compose** - Modern toolkit adoption 📱
- [x] **Material You** - Latest design system 🎨
- [x] **Smooth Animations** - Enhanced user experience ✨
- [x] **Compose Navigation** - Type-safe screen management 🧭
- [x] **Dynamic Colors** - Android 12+ support 🌈

---

## 🎯 Learning Outcomes

### **Skills Demonstrated:**
- 🏗️ **Modern Android Development** with Jetpack Compose
- 🎨 **Material Design 3** implementation
- ⚡ **Reactive UI** with state management
- 🎭 **Animation APIs** in Compose
- 🧭 **Navigation** in composable apps
- 📱 **Responsive Design** principles

### **Android Concepts Mastered:**
- Declarative UI paradigm
- Composable functions
- State hoisting and management
- Theme and styling in Compose
- Navigation component integration

---

## 🐛 Testing & Quality

### **Tested Scenarios:**
- ✅ Splash screen displays for exactly 3 seconds
- ✅ Smooth transition to main screen
- ✅ Name input field accepts text properly
- ✅ Welcome message personalization works
- ✅ Clear functionality resets the form
- ✅ UI adapts to different screen sizes
- ✅ Dark/Light theme switching

### **Performance:**
- ⚡ **Fast startup** - Optimized splash screen
- 🎯 **Smooth animations** - 60fps transitions
- 📱 **Low memory usage** - Efficient composables

---

## 📸 Screenshots

*(Add your app screenshots here)*

| Splash Screen | Main Screen | Welcome Message |
|---------------|-------------|-----------------|
| ![Splash](splash.png) | ![Main](main.png) | ![Welcome](welcome.png) |

---

## 🙏 Acknowledgments

- **Google** - For Jetpack Compose and Material You
- **Android Team** - Excellent documentation and samples
- **PROG7314 Lecturers** - Challenging and relevant project
- **JetBrains** - Kotlin language and great tooling

---

## 📄 License

This project is for educational purposes as part of PROG7314 coursework at [Your University].

---

## 🚀 Future Enhancements

*Want to extend this project? Here are some ideas:*
- 🔐 **User Profiles** with persistent storage
- 📚 **Study Features** integration with your API project
- 🌎 **Multi-language** support
- ☁️ **Cloud Sync** for user preferences

---

**🌟 Built with passion for modern Android development!**

**🎓 Liyakhanya Kitsili**  
**ST10279731**  
**PROG7314 - August 2025**

---

*"Keep composing amazing UIs! 🎨"*
