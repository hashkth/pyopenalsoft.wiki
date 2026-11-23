# API Reference

## PyOpenALSoft

`PyOpenALSoft` is a Python wrapper for OpenAL Soft that provides audio playback, device management, audio decoding, streaming, and 3D spatial audio functionality.

This reference documents the public API exposed by the library.

## Table of Contents

- [Initialization](#initialization)
- [Device](#device)
- [Context](#context)
- [AudioData](#audiodata)
- [Buffer](#buffer)
- [DistanceModel](#distancemodel)
- [Source](#source)
- [Listener](#listener)
- [Stream](#stream)
- [Basic Usage](#basic-usage)

---

## Initialization

These functions manage the OpenAL Soft library loader.

#### `init(path: Optional[str] = None) -> bool`

Loads the OpenAL Soft library.

| Parameter | Type | Description |
|---|---|---|
| `path` | `str \| None` | Optional path to the OpenAL Soft library. Uses the default search path when omitted. |

**Returns:** `bool` — Whether initialization succeeded.

#### `shutdown() -> None`

Unloads the OpenAL Soft library and resets the loader state.

#### `get_dll_path() -> str`

Returns the path of the currently loaded OpenAL Soft library.

**Returns:** `str` — Loaded library path.

---

## Device

Represents an audio output device.

#### `Device(name: str = "")`

Opens an audio device.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `name` | `str` | `""` | Device name. An empty string selects the default device. |

### Properties

#### `is_connected: bool`

Indicates whether the device is currently connected.

### Methods

#### `reopen(name: str = "") -> None`

Reopens the device using the specified name.

An empty name selects the default device.

#### `list_devices() -> List[str]`

Returns a list of available audio device names.

**Returns:** `List[str]`

---

## Context

Represents an OpenAL rendering context associated with an audio device.

#### `Context(device: Device)`

Creates and activates an OpenAL context for the specified device.

| Parameter | Type | Description |
|---|---|---|
| `device` | `Device` | Audio device to associate with the context. |

---

## AudioData

Loads audio files, exposes their metadata, and provides PCM decoding.

Supported formats:

- WAV
- MP3
- OGG

#### `AudioData(path: str, mono: bool = False)`

Loads audio metadata from a file.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `path` | `str` | Required | Audio file path. |
| `mono` | `bool` | `False` | Enables mono downmixing. |

### Properties

| Property | Type | Description |
|---|---|---|
| `sample_rate` | `int` | Sample rate in Hz. |
| `channels` | `int` | Number of audio channels. Returns 1 when mono is enabled. |
| `bits_per_sample` | `int` | Bits per sample. |
| `bytes_per_sample` | `int` | Bytes per sample. |
| `total_frames` | `int` | Total number of sample frames. |
| `total_samples` | `int` | Total samples across all channels. |
| `duration` | `float` | Audio duration in seconds. |
| `path` | `str` | Source audio file path. |
| `mono` | `bool` | Whether mono downmixing is enabled. |

### Methods

#### `decode() -> bytes`

Decodes the audio file into raw signed 16-bit PCM bytes.

**Returns:** `bytes` — Decoded PCM audio data.

---

## Buffer

Represents an OpenAL buffer containing decoded audio data.

#### `Buffer(audio_data: AudioData)`

Decodes the supplied audio data and uploads it into a new OpenAL buffer.

| Parameter | Type | Description |
|---|---|---|
| `audio_data` | `AudioData` | Audio data to decode and upload. |

---

## DistanceModel

Enumeration defining the attenuation curve used for distance-based audio gain.

### Available Values

| Value | Description |
|---|---|
| `DistanceModel.NONE` | No distance attenuation. |
| `DistanceModel.INVERSE` | Inverse distance attenuation. |
| `DistanceModel.INVERSE_CLAMPED` | Clamped inverse distance attenuation. |
| `DistanceModel.LINEAR` | Linear distance attenuation. |
| `DistanceModel.LINEAR_CLAMPED` | Clamped linear distance attenuation. |
| `DistanceModel.EXPONENT` | Exponential distance attenuation. |
| `DistanceModel.EXPONENT_CLAMPED` | Clamped exponential distance attenuation. |

---

## Source

Represents a 3D audio emitter that plays an OpenAL `Buffer`.

#### `Source()`

Creates a new audio source.

### Methods

| Method | Description |
|---|---|
| `play() -> None` | Starts or resumes playback. |
| `pause() -> None` | Pauses playback. |
| `stop() -> None` | Stops playback and rewinds to the beginning. |
| `reset() -> None` | Resets source state and properties. |

### Properties

| Property | Type | Description |
|---|---|---|
| `buffer` | `Buffer` | Attached audio buffer. |
| `gain` | `float` | Source volume multiplier. |
| `pitch` | `float` | Playback pitch multiplier. |
| `offset` | `float` | Playback position in seconds. |
| `looping` | `bool` | Enables or disables looping. |
| `relative` | `bool` | Determines whether position and velocity are relative to the listener. |
| `reference_distance` | `float` | Distance at which attenuation begins. |
| `rolloff_factor` | `float` | Distance attenuation strength. |
| `max_distance` | `float` | Maximum distance used by clamped attenuation models. |
| `playing` | `bool` | Whether the source is currently playing. |
| `paused` | `bool` | Whether the source is currently paused. |
| `stopped` | `bool` | Whether the source is currently stopped. |
| `position` | `Tuple[float, float, float]` | Source position `(x, y, z)`. |
| `velocity` | `Tuple[float, float, float]` | Source velocity `(x, y, z)` for Doppler shift. |

Properties with setters can be modified directly:

```python
source.gain = 0.5
source.pitch = 1.0
source.looping = True
source.position = (0.0, 0.0, -5.0)
source.velocity = (0.0, 0.0, 0.0)
```

---

## Listener

Represents the global 3D listener state.

The listener controls how spatial audio is perceived.

### Static Methods

#### `Listener.reset() -> None`

Resets listener properties to their default values.

### Properties

| Property | Type | Description |
|---|---|---|
| `gain` | `float` | Master listener gain. |
| `distance_model` | `DistanceModel` | Active distance attenuation model. |
| `position` | `Tuple[float, float, float]` | Listener position `(x, y, z)`. |
| `velocity` | `Tuple[float, float, float]` | Listener velocity `(x, y, z)`. |
| `orientation` | `Tuple[float, float, float, float, float, float]` | Forward and up vectors `(f_x, f_y, f_z, up_x, up_y, up_z)`. |

### Example

```python
Listener.position = (0.0, 0.0, 0.0)
Listener.velocity = (0.0, 0.0, 0.0)

Listener.orientation = (
    0.0, 0.0, -1.0,
    0.0, 1.0, 0.0
)
```

---

## Stream

Provides buffered audio streaming for playing files incrementally.

Unlike loading an entire file into an `AudioData` object and uploading it to a `Buffer`, a stream processes audio incrementally.

#### `Stream(path: str, buffer_size: int = 65536)`

Opens an audio file for streaming.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `path` | `str` | Required | Audio file path. |
| `buffer_size` | `int` | `65536` | Streaming buffer chunk size in bytes. |

### Methods

| Method | Description |
|---|---|
| `update() -> None` | Refills queued stream buffers. Call periodically during playback. |
| `play() -> None` | Starts or resumes streaming playback. |
| `pause() -> None` | Pauses streaming playback. |
| `stop() -> None` | Stops playback and resets stream position. |

**Important:** `update()` should be called periodically during playback to refill queued buffers.

### Properties

| Property | Type | Description |
|---|---|---|
| `playing` | `bool` | Whether the stream is currently playing. |
| `paused` | `bool` | Whether the stream is currently paused. |
| `stopped` | `bool` | Whether the stream is currently stopped. |
| `gain` | `float` | Stream volume multiplier. |
| `pitch` | `float` | Playback pitch multiplier. |
| `offset` | `float` | Playback offset in seconds. |
| `looping` | `bool` | Whether playback loops at the end. |
| `mono` | `bool` | Whether mono output is enabled. |
| `duration` | `float` | Total stream duration in seconds. |
| `progress` | `float` | Playback progress, typically between `0.0` and `1.0`. |
| `position` | `Tuple[float, float, float]` | Stream position `(x, y, z)`. |
| `velocity` | `Tuple[float, float, float]` | Stream velocity `(x, y, z)`. |

---

## Basic Usage

The following example demonstrates the general initialization and playback workflow using the library API.

```python
import pyopenalsoft as al

# Initialize OpenAL Soft
if not al.init():
    raise RuntimeError("Failed to initialize OpenAL Soft")

try:
    # Open the default audio device
    device = al.Device()

    # Create an OpenAL context
    context = al.Context(device)

    # Load audio data
    audio = al.AudioData("audio.wav")

    # Create an OpenAL buffer
    buffer = al.Buffer(audio)

    # Create an audio source
    source = al.Source()
    source.buffer = buffer

    # Configure playback
    source.gain = 1.0
    source.pitch = 1.0
    source.looping = False

    # Play audio
    source.play()

finally:
    al.shutdown()
```

---

## Notes

- Initialize OpenAL Soft using `init()` before using the audio functionality.
- Use `Device` to select and manage audio output devices.
- Create a `Context` associated with the selected device.
- Use `AudioData` and `Buffer` for decoded, buffer-based playback.
- Use `Source` for playback control and 3D spatial positioning.
- Use `Listener` to configure global spatial audio properties.
- Use `Stream` for incremental audio playback.
- Call `Stream.update()` periodically while streaming.

---