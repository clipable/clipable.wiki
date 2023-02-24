# Debug
- **DEBUG=true** - This environment variable enables debug mode. In debug mode, the application provides additional information about the operation of the system. As well as disabling CSRF token enforcement and adding additional CORS leeway. Debug mode is useful for diagnosing issues or testing new configurations.
# Server Configuration
- **LISTENADDR=:8080** - This environment variable configures the IP address and port for the application to listen on.
# FFmpeg Configuration
- **FFMPEG_CONCURRENCY=1** - This environment variable sets the maximum number of concurrent FFmpeg processes that the application can run. By default, the value is set to 1.

-  **FFMPEG_THREADS=0** - This environment variable sets the maximum number of threads to use for a single FFmpeg process. By default, the value is set to 0, which means that FFmpeg will determine the optimal number of threads to use automatically.

- **FFMPEG_PRESET=medium** - This environment variable sets the compression preset that FFmpeg will use. The preset determines the balance between compression speed and compression efficiency. The available options include "ultrafast," "superfast," "veryfast," "faster," "fast," "medium," "slow," "slower," "veryslow," and "placebo."

- **FFMPEG_TUNE=film** - This environment variable sets the tuning option for FFmpeg. The tuning option fine-tunes the compression process for specific types of video content. The available options include "film," "animation," "grain," "stillimage," "psnr," "ssim," "zerolatency", and "fastdecode."

# Database Configuration
- **DB_HOST=postgres** - This environment variable sets the hostname used when connecting to the database server.

- **DB_PORT=5432** - This environment variable sets the port number used when connecting to the database server.

- **DB_USER=postgres** - This environment variable sets the username used when connecting to the database server.

- **DB_PASSWORD=postgres** - This environment variable sets the password used when connecting to the database server.

- **DB_NAME=postgres** - This environment variable sets the name used when connecting to the database.

- **DB_IDHASHKEY=mydbidkeythatishouldchange123** - This environment variable sets the key for encrypting the database IDs. It should be noted that changing this value will break existing URL's and could cause conflicting IDs.

# Security Configuration
- **COOKIE_KEY=mycookiekey12345** - This environment variable sets the encryption key for cookies. The key must be 16, 24, or 32 bytes long (AES-128, AES-192, or AES-256).

- **COOKIE_DOMAIN=localhost** - This environment variable sets the domain for cookies.

- **S3_BUCKET=clips** - This environment variable sets the name of the S3 bucket where videos will be stored.

- **S3_ACCESS=minio** - This environment variable sets the access key for the S3 storage provider.

- **S3_SECRET=myminiokeythatishouldchange123** - This environment variable sets the secret key for the S3 storage provider.

- **S3_ADDRESS=minio:9000** - This environment variable sets the URL for the S3 storage provider.