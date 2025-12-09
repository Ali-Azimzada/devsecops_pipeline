# Dockerfile
FROM node:18

# App qovluğunu əlavə et
WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .

# Build varsa
# RUN npm run build

EXPOSE 3000
CMD ["node", "src/index.js"]
