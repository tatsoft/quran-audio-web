# Quran Audio Server
# Serves Quran audio (MP3) + index.json over HTTP, with range support.
#
# For Unraid, use bind mounts:
#   - /mnt/user/media/ayatq:/usr/share/nginx/html/ayatq:ro
#   - /mnt/user/media/ayatq/quran-index.json:/usr/share/nginx/html/ayatq/quran-index.json:ro
#   - /mnt/user/media/ayatq/quran-config.json:/usr/share/nginx/html/ayatq/quran-config.json:ro

FROM nginx:alpine

# Custom nginx config for audio streaming
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
