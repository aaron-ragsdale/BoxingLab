# BoxingLab

[Launch BoxingLab](https://aaron-ragsdale.github.io/BoxingLab/)

Camera-controlled 3D boxing training with Three.js, Rapier 3D and MediaPipe Pose Landmarker Full. Enable GitHub Pages from Settings > Pages > Deploy from a branch > main / root if needed.

## Training
Enable the camera, keep both shoulders, elbows and wrists visible, raise your fists into a comfortable guard and calibrate. Choose a round duration and difficulty.

- Pad practice: follow left/right straight, hook and uppercut prompts.
- Cadence challenge: memorize and repeat sequences of two to four punches within response deadlines.
- Heavy bag: mix recognized punches and see the suspended bag respond to simulated impulses.
- Score rewards correctness, normalized movement speed and response time. Misses break combos. Export round events as JSON.

## Implementation notes
Pose inference is local; libraries and model weights initially download from CDNs. No API key is required. Punch recognition is heuristic and requires camera testing and threshold tuning. Pad scoring uses gestures, not collision detection. The memory challenge tests ordered recall rather than exact rhythmic timing. Bag motion is simulated, not measured impact force. Use controlled air punches with clear space around you; never strike the screen.
