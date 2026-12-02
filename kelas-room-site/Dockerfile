FROM node:22-alpine
WORKDIR /app
RUN apk add --no-cache unzip
COPY . /tmp/package
RUN cat /tmp/package/bundle.chunk-* > /tmp/archive.b64 \
 && base64 -d /tmp/archive.b64 > /tmp/archive.zip \
 && unzip /tmp/archive.zip -d /tmp/bundle \
 && unzip /tmp/bundle/kelas-room-app.zip -d /app \
 && npm install --omit=dev \
 && mkdir -p /tmp/kelas-data
ENV NODE_ENV=production
ENV DATA_DIR=/tmp/kelas-data
EXPOSE 10000
CMD ["npm", "start"]
