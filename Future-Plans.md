These are what I'm thinking to implement in near future.

# Common
- [x] select program and preview as a source
- [x] multi-threading to avoid dropping frames or interleave frame to process and scatter the steps of calculation to frames.
- [x] dock to show all of them easily
- [x] select area by mouse
- [ ] scale filter

# Vectorscope
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#vectorscope)
  - [x] mode; gray, color, etc.
  - [x] intensity
  - [ ] envelope
  - [ ] graticule (On/off is implemented but color has not been configurable yet.)
  - [x] graticule-flags; name, white, black
  - [ ] opacity
  - [ ] bgopacity
  - [ ] thresholds
  - [x] colorspace
  - [ ] tint
- [x] skin tone line
- [x] use effect to convert to YUV for performance
- [x] zoom (like Kdenlive)

# Waveform
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#waveform)
  - [x] mode; row, column
  - [x] intensity
  - [x] mirror (Scene item can be flipped.)
  - [x] display; overlay, stack, parade.
  - [x] components
  - [ ] envelope
  - [ ] filter
  - [x] graticule
  - [ ] graticule-flags
  - [ ] opacity
  - [ ] scale; digital, millivolts, ire
  - [ ] bgopacity
  - [ ] tint
  - [x] format; RGB, YUV

# Histogram
- [ ] features from [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html#histogram)
  - [x] level-heights
  - [ ] scale-heights
  - [x] display-mode; stack, parade, overlay
  - [x] level-mode; linear, logarithmic
  - [ ] components
  - [ ] fgopacity
  - [ ] bgopacity

# Others
- [x] Zebra
- [x] False color
