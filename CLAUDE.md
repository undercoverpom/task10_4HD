# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI-powered cap style recommendation web application built with Node.js and Express. The system provides personalized cap recommendations through two methods:
1. **Text-based analysis**: Analyzes user's written style preferences using keyword matching
2. **Face analysis**: Uses TensorFlow.js with Blazeface model to detect face shape and recommend caps

## Development Commands

### Running the Application
```bash
npm start                # Start the Express server on port 3000 (or PORT env var)
```

### Building Client-Side JavaScript
```bash
npm run build           # Build src/image-processing.js with Parcel
npm run watch           # Watch mode for development with Parcel
```

Note: The build commands reference `src/image-processing.js` which needs to be created for client-side face analysis functionality.

## Architecture & Key Components

### Server Architecture (index.js)
- **Express server** with EJS templating
- **Port**: 3000 by default, configurable via `process.env.PORT`
- **Static files**: Served from `public_html/` directory
- **Middleware**: Morgan for logging, express.json() and express.urlencoded() for body parsing

### Routes
- `GET /` - Main page with style input form (renders index.ejs)
- `POST /process-text` - Processes text-based style preferences
- `POST /process-face` - Processes face analysis data from client-side

### EJS Templates
Templates are in the **root directory** but should be moved to a `views/` directory (app expects them at `path.join(__dirname, 'views')`):
- `header.ejs` - HTML head, navigation, Bootstrap/TensorFlow.js CDN imports
- `footer.ejs` - Closing HTML tags and scripts
- `index.ejs` - Main landing page with dual input forms
- `recommendations.ejs` - Results page showing cap recommendations
- `404.ejs` - Not found error page
- `error.ejs` - General error page

### Recommendation Logic

#### Text-Based Recommendations (index.js:25-131)
Function `getStyleBasedRecommendations(preferences)` uses keyword matching:
- **Athletic/Sport**: Matches "sport", "athletic", "baseball" → Premium Baseball Cap
- **Casual**: Matches "casual", "relaxed", "everyday" → Classic Dad Hat
- **Street/Urban**: Matches "street", "urban", "hip" → Snapback Cap
- **Outdoor**: Matches "sun", "protect", "outdoor" → Wide Brim Sun Cap
- Falls back to 3 default recommendations if no matches

#### Face-Based Recommendations (index.js:220-274)
Function `getCapRecommendations(faceShape)` maps face shapes to optimal cap styles:
- **Oval**: Classic Baseball Cap, Premium Fitted Cap (versatile styles)
- **Round**: Structured Snapback, Five Panel Cap (adds definition)
- **Square**: Curved brim, soft construction caps (not fully implemented)
- **Oblong**: Wide brim, low profile caps (not fully implemented)

Function `getOptimalFeatures(faceShape)` provides feature recommendations:
- Oval: Medium brim, standard crown
- Round: Structured crown, angular design
- Square: Curved brim, soft fabric
- Oblong: Wide brim, low profile

### Client-Side Architecture
- **TensorFlow.js** (v3.11.0) and **Blazeface** (v0.0.7) loaded via CDN in header.ejs
- Face detection is meant to run **client-side** for privacy
- Results are POSTed to `/process-face` endpoint
- Missing: The actual client-side JavaScript (`src/image-processing.js`) needs to be implemented

## Known Issues & Important Notes

### Critical Bug
In `index.js:160`, the variable name is incorrect:
```javascript
recommendations: recommendationsWithAnalysis,  // WRONG - variable doesn't exist
```
Should be:
```javascript
recommendations: recommendations,
```

### Directory Structure Issues
1. **EJS files are in root** but app expects them in `views/` directory
2. **No `public_html/` directory** exists yet (needed for static assets)
3. **No `src/` directory** or `src/image-processing.js` (needed for Parcel build)

### Missing Implementation
- Client-side face detection JavaScript is not implemented
- Photo upload functionality exists in UI but backend processing is incomplete
- Square and oblong face shape recommendations are incomplete (index.js:270 ends abruptly)

## Dependencies

### Production
- `express` (^4.21.2) - Web framework
- `ejs` (^3.1.10) - Templating engine
- `morgan` (^1.10.0) - HTTP request logger
- `@tensorflow/tfjs` (^4.22.0) - Machine learning library
- `@tensorflow-models/blazeface` (^0.1.0) - Face detection model
- `natural` (^8.0.1) - NLP library (installed but not actively used)

### Development
- `parcel` (^2.13.3) - Bundler for client-side code

## Development Workflow

### Project Setup
1. Create missing directories: `mkdir -p views public_html/js src`
2. Move EJS files to views: `mv *.ejs views/`
3. Implement `src/image-processing.js` for client-side face detection
4. Fix the bug in index.js:160

### Testing Recommendations
- Test text input: Use keywords like "sport", "casual", "street", "outdoor"
- Test edge cases: Empty input, very long text, special characters
- Face analysis: Not yet functional - needs client-side implementation

### Extending the System
- Add more cap styles by extending `getStyleBasedRecommendations()`
- Improve keyword matching using the `natural` NLP library
- Complete square/oblong face shape recommendations
- Add user feedback mechanism to improve recommendations

## Code Style Notes
- Uses ES6 arrow functions and template literals
- Bootstrap 5.3.3 for responsive design
- jQuery 3.7.1 included (mainly for Bootstrap compatibility)
- Custom CSS in header.ejs for carousel, cards, and processing overlay
