# backend/Dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package.json dan package-lock jika ada
COPY package*.json ./

# Install dependencies sesuai cara run-mu
RUN npm install

# Copy seluruh backend source code
COPY . .

# Expose port backend
EXPOSE 4000

# Healthcheck
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s \
  CMD wget -qO- http://localhost:4000/api/health || exit 1

# Jalankan sesuai instruksi project
CMD ["npm", "start"]
