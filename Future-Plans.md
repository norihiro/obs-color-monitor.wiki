These are what I'm thinking to implement in near future.

# Common
- [ ] select program and preview as a source
- [ ] multi-threading to avoid dropping frames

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
- [ ] skin color line

# Waveform
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#waveform)
  - [ ] mode; row, column
  - [x] intensity
  - [ ] mirror
  - [x] display; overlay, stack, parade.
  - [ ] components
  - [ ] envelope
  - [ ] filter
  - [ ] graticule
  - [ ] graticule-flags
  - [ ] opacity
  - [ ] scale; digital, millivolts, ire
  - [ ] bgopacity
  - [ ] tint
  - [ ] format; RGB, YUV

# Histogram
- [ ] implement histogram source
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#histogram)
  - [ ] level-heights
  - [ ] scale-heights
  - [ ] display-mode; stack, parade, overlay
  - [ ] level-mode; linear, logarithmic
  - [ ] components
  - [ ] fgopacity
  - [ ] bgopacity

