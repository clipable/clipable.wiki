# Controlling FFmpeg's Memory usage
As a server owner, you may be experiencing memory exhaustion issues while FFmpeg is running during Clipable's encoding process. These issues can be challenging to diagnose and fix, but this article aims to help you understand the factors contributing to FFmpeg's memory usage and how to reduce it.

## Factors Contributing to FFmpeg's Memory Usage
There are several factors that contribute to FFmpeg's memory usage, including:

- Threads: The number of threads used by FFmpeg significantly affects memory usage. While more threads can improve performance, they require more memory, and the optimal number of threads depends on the specific hardware.

- Video resolution, codec, and bitrate: Larger resolutions, higher bitrates, and different codecs have different memory requirements, and video processing may require additional memory.

- Quality Presets: Clipable lets you specify the target output quality presets a video can be encoded to. Every additional output quality preset requires more memory during the encoding process.

## Reducing FFmpeg's Memory Usage
To reduce memory usage when using FFmpeg, you can take the following steps:

- Limit threads: Limiting the number of threads used by FFmpeg can reduce its memory usage. Depending on your server's hardware and the codec being used, the optimal number of threads may vary. It's recommended to limit thread usage first in the case of high memory usage as it's your only control that doesn't impact video quality.

As an example, given a 1440p/60FPS/8-bit H.264 Video:
| Threads | Memory Usage |
|---------|--------------|
| 1       | 2.74Gb       |
| 8       | 4.01Gb       |
| 16      | 5.26Gb       |
| 32      | 8.66Gb       |

- Removing quality presets: Reducing the amount of output formats FFmpeg has to produce for a given video can also significantly effect how much memory it requires while transcoding a video. However, this limits the quality presets available on the frontend player.

- Use `FFMPEG_TUNE=zerolatency` option: In some cases, you may need to use the "zerolatency" option, which reduces the memory requirements at the cost of video quality. This option is frequently used for real-time video streaming applications where low latency is critical as it lowers the frame buffer size.