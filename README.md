# Virtual Glasses Try-On

An Instagram-filter-style virtual try-on feature for fashion glasses built with Next.js, TypeScript, and TensorFlow.js. Customers can try on 5 different glasses models in real-time using their webcam.

## 🚀 Features

- **Real-Time Face Detection**: Uses TensorFlow.js with MediaPipe FaceMesh for accurate 468-point facial landmark detection
- **Live AR Overlay**: Glasses follow your face movements with proper scaling and rotation
- **5 Glasses Models**: Classic Black, Modern Silver, Vintage Brown, Aviator Gold, and Cat Eye Red
- **Mobile Friendly**: Works on desktop and mobile browsers with front camera support
- **Modern UI**: Built with Tailwind CSS with purple/pink gradient design

## 🛠️ Tech Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Face Detection**: TensorFlow.js + @tensorflow-models/face-landmarks-detection
- **Rendering**: HTML5 Canvas 2D
- **Bundler**: Turbopack

## 📦 Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## 🎯 Usage

1. Open [http://localhost:3000](http://localhost:3000) in your browser
2. Click "Start Virtual Try-On"
3. Allow camera access when prompted
4. Position your face in the center of the frame
5. Select different glasses from the collection to try them on
6. Move your head to see glasses from different angles

## 📁 Project Structure

```
/app
  /try-on
    page.tsx                    # Virtual try-on page
  page.tsx                      # Landing page
  layout.tsx                    # Root layout

/components
  /virtual-try-on
    CameraFeed.tsx              # Webcam access & video stream
    GlassesOverlay.tsx          # Canvas rendering of glasses
    GlassesSelector.tsx         # UI for selecting glasses
    VirtualTryOn.tsx            # Main container component

/lib
  /face-detection
    detector.ts                 # TensorFlow.js FaceDetector class
    utils.ts                    # Coordinate transformations
  glasses-data.ts               # Glasses models configuration
  generate-mock-glasses.ts      # Mock glasses SVG generation

/types
  glasses.ts                    # TypeScript interfaces
```

## 🎨 How It Works

1. **Camera Access**: Uses `getUserMedia` API to access the webcam
2. **Face Detection**: TensorFlow.js FaceMesh model detects 468 facial landmarks at ~30fps
3. **Landmark Extraction**: Identifies key points (eyes, nose bridge) for glasses placement
4. **Position Calculation**: Calculates glasses position, scale, and rotation based on face geometry
5. **Canvas Rendering**: Draws glasses overlay on HTML5 canvas with proper transformation
6. **Real-Time Loop**: Uses `requestAnimationFrame` for smooth 30fps rendering

## 🔧 Configuration

### Adding New Glasses

To add more glasses models, edit `/lib/glasses-data.ts`:

```typescript
export const glassesModels: GlassesModel[] = [
  {
    id: 'your-model-id',
    name: 'Your Model Name',
    image: '/glasses/your-model.png',
    description: 'Description of your glasses',
    style: 'modern', // classic | modern | vintage | aviator | cat-eye
  },
  // ... existing models
];
```

Then add the corresponding image to `/public/glasses/` directory or update the SVG in `generate-mock-glasses.ts`.

## 🌐 Browser Support

| Browser | Desktop | Mobile |
|---------|---------|--------|
| Chrome  | ✅      | ✅     |
| Firefox | ✅      | ✅     |
| Safari  | ✅      | ✅     |
| Edge    | ✅      | ✅     |

## 📱 Mobile Optimization

- Uses `facingMode: 'user'` for front camera
- Responsive canvas sizing
- Touch-friendly UI for glasses selection
- Optimized performance for mobile devices

## 🚀 Deployment

### Vercel (Recommended)

The easiest way to deploy is using [Vercel Platform](https://vercel.com/new):

1. Push your code to GitHub
2. Import your repository in Vercel
3. Deploy with one click

Or use the Vercel CLI:

```bash
npm i -g vercel
vercel
```

## ⚡ Performance

- **Target FPS**: 30fps for smooth AR experience
- **Model Load Time**: ~2-3 seconds (one-time load)
- **Detection Latency**: ~30ms per frame
- **Memory Usage**: ~200MB (includes TensorFlow.js models)

## 🐛 Troubleshooting

### Camera not working
- Ensure browser has camera permissions
- Check if camera is being used by another application
- Use HTTPS in production (required for camera access)

### Face detection not working
- Ensure good lighting conditions
- Position face clearly in center of frame
- Wait for "Face Detected" status indicator

### Dev server issues
- The project uses Turbopack by default
- Uses `tfjs` runtime for TensorFlow.js (avoids @mediapipe/face_mesh dependency issues)

## 🔮 Future Enhancements

- Photo capture and download feature
- 3D glasses models with Three.js
- Multi-face support
- Social media sharing
- Virtual try-on history
- Prescription lens customization

## 📄 License

MIT License - feel free to use this project for your fashion glasses brand!

## 👤 Author

Built for fashion glasses brand owners who want to offer virtual try-on experiences to their customers.
# glasses-virtual-tryon
