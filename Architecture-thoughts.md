### Goals

- be able to create simple and complex patterns & animations (call them "scenes"/"clips"/?)
- be able to combine several patterns into a "composition"
   - (methods of composition/blend modes? is it always additive, or are there other options?)
- be able to modify patterns (or the entire composition) with simple or complex transformations, independently chosen (like FFGL effects)
- be able to drive any points or parameters of a pattern or effect by:
   - MIDI or OSC events
   - audio FFT
   - beat clock (MIDI or detected)
   - *with as little latency as possible*

### Some possible pattern sources ("generators"?)

* Simple polygon with point locations controllable via MIDI/OSC
* Spirograph 
* Live-editable Javascript
* ILDA file loaded from disk

### Some possible transformations/effects

* Rotate/scale/skew pattern
* Clone pattern in a grid
* Modulate all lines with audio waveform
* Replace every line segment in pattern with another pattern
* Add noise to points 

### Some implementation requirements

* a user-facing representation of laser patterns that enables composition and transformation
* main thread for UI which is not blocked by any operations, and does not block real-time activity
* audio thread to receive frames from soundcard and perform FFT & other analysis
* laser thread to feed DAC
* fast conversion of laser pattern representation to DAC structures (adding dwell points, splitting long lines, clipping to safety zone)

### Questions

* How is the pattern conversion clocked? At one level, the audio driver frame rate will drive the conversion process. But we still have to decide how much of the queue we want to convert in a given audio frame. Ideally you'd do all of it in one audio frame, so all of the pattern is reacting to the same audio, but it might produce better results to do a partial pattern per audio frame.

### Proposal A

Handle audio and laser data in a single real-time thread.

The UI thread stuffs pattern information into a thread-safe shared queue, and the real-time thread receives a buffer from the audio input device, performs FFT, pulls pattern data from the queue, transforms the pattern data according to the FFT results and simultaneously puts it in the laser DAC format and sends it to the DAC driver.

**Results:** Implemented the laser half of this strategy (not the audio buffer portions.) A timer in the UI thread builds a new pattern buffer at 60fps, and then signals frame completion with a condition variable. The laser thread waits on this condition variable, then converts the patterns to DAC points and writes them to the DAC. **Pros:** Works fine, constant framerate (hiccups in event ordering when DAC write takes more than 16ms, but does not result in a visible hiccup on my old analog scope.) **Cons:** will be ugly to integrate audio into this strategy. The UI thread FPS timer is kind of unnecessary. Does too much work reassembling patterns; ideally this is a persistent structure that is only modified when UI operations modify the pattern parameters.

### Proposal B

Separate threads for audio device and laser device. Audio thread is responsible for frame-rate timer. Every N samples it assembles FFT and signals "FFT frame" readiness to laser thread. Laser thread locks and walks the pattern structure created by UI thread, folding FFT data into it.

