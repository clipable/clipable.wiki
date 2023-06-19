# Debug
- **DEBUG=true** - This environment variable enables debug mode. In debug mode, the application provides additional information about the operation of the system. As well as adding additional CORS leeway. Debug mode is useful for diagnosing issues or testing new configurations.
# Server Configuration
- **LISTENADDR=:8080** - This environment variable configures the IP address and port for the application to listen on.
- **METRICSLISTENADDR=127.0.0.1:9991** - This environment variable configures the IP address and port for prometheus metrics to listen on.
- **MAX_UPLOAD_SIZE=5gb** - This environment variable controls the maximum video size that can be uploaded.
- **ALLOW_REGISTRATION=true** - This environment variable controls whether the front and backend should allow registration. 
# FFmpeg Configuration
- **FFMPEG_CONCURRENCY=1** - This environment variable sets the maximum number of concurrent FFmpeg processes that the application can run. By default, the value is set to 1.

-  **FFMPEG_THREADS=0** - This environment variable sets the maximum number of threads to use for a single FFmpeg process. By default, the value is set to 0, which means that FFmpeg will determine the optimal number of threads to use automatically.

- **FFMPEG_PRESET=medium** - This environment variable sets the compression preset that FFmpeg will use. The preset determines the balance between compression speed and compression efficiency. The available options include "ultrafast," "superfast," "veryfast," "faster," "fast," "medium," "slow," "slower," "veryslow," and "placebo."

- **FFMPEG_TUNE=film** - This environment variable sets the tuning option for FFmpeg. The tuning option fine-tunes the compression process for specific types of video content. The available options include "film," "animation," "grain," "stillimage," "psnr," "ssim," "zerolatency", and "fastdecode."

- **FFMPEG_CODEC=libx264** - This environment variable configures the default ffmpeg codec used. By default this is libx264, but when using nvenc it should be h264_nvenc. There are more flags that also need to be changed when attempting to use a GPU, you can read more [here.](https://github.com/clipable/clipable/wiki/FFmpeg-GPU-Support)

- **FFMPEG_QUALITY_PRESETS=...** - This environment variable sets the output targets when encoding a given video. By default, the presets are:  

  | Width | Height | FPS | Bitrate (Mbps) |
  |-------|--------|-----|----------------|
  | 640   | 360    | 30  | 1              |
  | 854   | 480    | 30  | 1.5            |
  | 1280  | 720    | 30  | 5              |
  | 1920  | 1090   | 30  | 8              |
  | 1920  | 1080   | 60  | 12             |
  | 2560  | 1440   | 30  | 16             |
  | 2560  | 1440   | 60  | 24             |
  | 3840  | 2160   | 30  | 45             |
  | 3840  | 2160   | 60  | 68             |
  | 7680  | 4320   | 30  | 160            |
  | 7680  | 4320   | 60  | 240            |

  These presets are derived from Youtube's recommended bitrate tables that can be found [here](https://support.google.com/youtube/answer/1722171?hl=en#zippy=%2Cbitrate). 

  If you chose to provide a custom variable, it will completely overwrite the quality presets with whatever is specified in the new variable. Please also note the format must be 16:9. The format is: `{WIDTH}x{HEIGHT}-{FPS}@{BITRATE},{WIDTH}x{HEIGHT}-{FPS}@{BITRATE}, etc.`  

  With the default presets being: `640x360-30@1,854x480-30@2.5,1280x720-30@5,1920x1080-30@8,1920x1080-60@12,2560x1440-30@16,2560x1440-60@24,3840x2160-30@45,3840x2160-60@68,7680x4320-30@160,7680x4320-60@240`  

  Changing this variable will not retroactively convert previously uploaded clips but will affect clips uploaded after the change.
# Database Configuration
- **DB_HOST=postgres** - This environment variable sets the hostname used when connecting to the database server.

- **DB_PORT=5432** - This environment variable sets the port number used when connecting to the database server.

- **DB_USER=postgres** - This environment variable sets the username used when connecting to the database server.

- **DB_PASSWORD=postgres** - This environment variable sets the password used when connecting to the database server.

- **DB_NAME=postgres** - This environment variable sets the name used when connecting to the database.

- **DB_IDHASHKEY=mydbidkeythatishouldchange123** - This environment variable sets the key for encrypting the database IDs. It should be noted that changing this value will break existing URL's and could cause conflicting IDs.

# Security Configuration
- **COOKIE_KEY=mycookiekey12345** - This environment variable sets the password used to derive the cookie encryption key.

- **COOKIE_DOMAIN=mydomain.com** - This environment variable sets the domain for cookies.

- **S3_BUCKET=clips** - This environment variable sets the name of the S3 bucket where videos will be stored.

- **S3_ACCESS=minio** - This environment variable sets the access key for the S3 storage provider.

- **S3_SECRET=myminiokeythatishouldchange123** - This environment variable sets the secret key for the S3 storage provider.

- **S3_ADDRESS=minio:9000** - This environment variable sets the URL for the S3 storage provider.

- **S3_SECURE=false** - This environment variable sets whether SSL should be enforced when connecting to `S3_ADDRESS`