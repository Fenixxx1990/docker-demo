FROM node:16-alpine AS node

# 1. Добавляем системные зависимости для сборки нативных модулей (sharp, node-gyp)
# Мы устанавливаем их в начале, чтобы npm install мог ими воспользоваться
RUN apk add --no-cache \
    python3 \
    make \
    g++ \
    vips-dev

WORKDIR /app

COPY package*.json ./

# 2. Обновляем npm (опционально, но полезно для стабильности)
RUN npm install -g npm@latest

RUN npm install

COPY . .

# Переходим в директорию конкретного приложения
WORKDIR /app/apps/app

# Доустанавливаем типы
RUN npm install @types/minimatch --save-dev

ARG env=prod
# Запускаем билд фронтенда
RUN CI=false SKIP_PREFLIGHT_CHECK=true TSC_COMPILE_ON_ERROR=true PUBLIC_URL=http://127.0.0.1:3001 npm run build

# --- Финальный этап на Nginx ---
FROM nginx:1.13
COPY --from=node /app/apps/app/build /usr/share/nginx/html
COPY ./apps/app/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80