## Setting Up Your Own Scene

1. Create your scene in Spline
2. Set up the camera:
   - Select your camera in the Objects panel
   - For best results, use Orthographic camera type
   - Make sure the camera is not locked or constrained

3. Set up camera variables in Spline:
   - Select your camera in the Objects panel
   - In the Events panel, create a "Start" event
   - Add three "Set Variable" actions:
     - `CameraX`: Link to Camera Position X
     - `CameraY`: Link to Camera Position Y
     - `CameraZ`: Link to Camera Position Z

Here's how your Spline settings should look:
![Spline Camera Variables Setup](images/spline.png)

4. Export your scene:
   - Click the "Export" button in Spline
   - Choose "Web" as the export type
   - Copy the scene URL (it should end with `.splinecode`)

5. Load your scene:
   - In the application, expand the "Scene" folder in the controls
   - Paste your scene URL in the "Scene URL" field
   - Click "Load Scene" to apply


## Keyboard Shortcuts

- Press `d` to toggle visibility of the video feed, debug overlay, and controls panel (d for debug/display)

## How install

To run the project locally:

1. Clone the repository
2. Start a local server (e.g., `python3 -m http.server 8000`)
3. Open `http://localhost:8000` in your browser
4. Allow camera access when prompted