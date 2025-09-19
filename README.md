# ProImageProcessor

Professional Image Processing Application with **Qt 6** and **OpenCV 4.x**
ProImageProcessor/
├── MainWindow.h/cpp      # Main application window
├── main.cpp              # Application entry point
├── ProImageProcessor.pro # Qt project file
├── config/               # Application settings (planned)
├── tools/                # Filter implementations (planned)
└── docs/                 # Documentation (planned)

## 🚀 Features (Planned)
- Image Filters: Blur, Grayscale, Brightness/Contrast, Sharpen, Edge Detection, Sepia
- Interactive Drawing with customizable brush
- Crop Tool with selection
- Undo/Redo system
- Light/Dark theme support
- Async processing for performance

## 🛠️ Tech Stack
- **Frontend:** Qt 6 Widgets (C++)
- **Backend:** OpenCV 4.x for image processing
- **Architecture:** MVC pattern with Strategy for filters
- **Build:** qmake (Qt Creator)

## 📋 Build Instructions

### Prerequisites
- Qt 6.x
- OpenCV 4.x (optional for now)

### With Qt Creator
1. Open `ProImageProcessor.pro` in Qt Creator
2. Select Qt 6.x kit
3. Build (Ctrl+B) and Run (Ctrl+R)

## 📁 Project Structure

## 📈 Development Roadmap
- [x] Basic Qt project setup
- [x] MainWindow architecture with signals/slots
- [ ] UI implementation (toolbar, image labels)
- [ ] OpenCV integration for image loading
- [ ] Filter system (Blur, Gray, etc.)
- [ ] Drawing functionality
- [ ] GitHub integration and CI/CD

## 🤝 Contributing
Pull requests welcome! See the [roadmap](#development-roadmap) for planned features.

## 📄 License
MIT License - see `LICENSE` file for details.
