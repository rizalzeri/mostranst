# ----------------------------
# base deps (install)
# ----------------------------
FROM node:18-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm install --silent
COPY . .

# ----------------------------
# build (production static)
# ----------------------------
FROM deps AS build
# build script harus menghasilkan folder build/dist sesuai project (sesuaikan jika CRA: "build" -> /app/build)
RUN npm run build

# ----------------------------
# dev target: run react dev server (listen 0.0.0.0:3000)
# ----------------------------
FROM node:18-alpine AS dev
WORKDIR /app
COPY --from=deps /app /app

ENV NODE_ENV=development
ENV HOST=0.0.0.0
ENV PORT=3000
EXPOSE 3000

# Jika CRA, sembunyikan warning headless CI:
ENV CI=true

# Gunakan sh -c agar env var berlaku untuk npm start
CMD ["sh", "-c", "npm install --silent && npm start"]

# ----------------------------
# production nginx target (serve static)
# ----------------------------
FROM nginx:alpine AS prod
# copy custom nginx.conf jika ada
COPY nginx.conf /etc/nginx/nginx.conf
# adjust path if build output is /app/build or /app/dist
COPY --from=build /app/build /usr/share/nginx/html

RUN chown -R nginx:nginx /usr/share/nginx/html \
    && chmod -R 755 /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
