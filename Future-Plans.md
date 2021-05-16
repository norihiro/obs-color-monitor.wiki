These are what I'm thinking to implement in near future.

# Common
- [ ] select program and preview as a source
- [ ] multi-threading to avoid dropping frames
- [ ] dock to show all of them easily

# Vectorscope
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#vectorscope)
  - [ ] mode; gray, color, etc.
  - [x] intensity
  - [ ] envelope
  - [ ] graticule (On/off is implemented but color has not been configurable yet.)
  - [x] graticule-flags; name, white, black
  - [ ] opacity
  - [ ] bgopacity
  - [ ] thresholds
  - [x] colorspace
  - [ ] tint
- [x] skin color line
- [ ] use effect to convert to YUV for performance

# Waveform
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#waveform)
  - [ ] mode; row, column
  - [x] intensity
  - [ ] mirror
  - [x] display; overlay, stack, parade.
  - [ ] components
  - [ ] envelope
  - [ ] filter
  - [x] graticule
  - [ ] graticule-flags
  - [ ] opacity
  - [ ] scale; digital, millivolts, ire
  - [ ] bgopacity
  - [ ] tint
  - [ ] format; RGB, YUV

# Histogram
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#histogram)
  - [ ] level-heights
  - [ ] scale-heights
  - [x] display-mode; stack, parade, overlay
  - [x] level-mode; linear, logarithmic
  - [ ] components
  - [ ] fgopacity
  - [ ] bgopacity

