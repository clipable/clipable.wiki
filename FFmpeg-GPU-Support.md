We currently include `nvenc` enabled docker images in our registry, and a sample `gpu.docker-compose.yml` showing how to run Clipable with GPU support.  

# OpenenCodeSessionEx failed: out of memory
It's pretty likely if you're using a consumer grade GPU from Nvidia you will have a limit on the number of nvenc sessions you can concurrently run. You can view your limit [here.](https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new) 

There will likely be issues if your limit is anywhere under 8 or so, as we create many output files from a single input video for all the different quality presets.  
To fix this, we automatically attempt to patch the Nvidia drivers passed into the container. Using https://github.com/keylase/nvidia-patch we can bypass the limit on nvenc sessions without affecting the host. This does have a limited matrix of supported driver versions, so you'll want to make sure you're using nvidia drivers covered by the patch repo.  

# Environment Variables
- **FFMPEG_CODEC=libx264** - This environment variable configures the default ffmpeg codec used. By default this is libx264, but when using nvenc it should be `h264_nvenc`.
- **FFMPEG_TUNE** and **FFMPEG_PRESET** - These environment variables also have different values when using nvenc that can be found [here](https://gist.github.com/nico-lab/e1ba48c33bf2c7e1d9ffdd9c1b8d0493)