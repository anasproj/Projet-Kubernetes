FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci 

COPY index.html vite.config.js
COPY server.js ./

RUN npm run build

FROM nginx:1.27-alpine
COPY nginx/default.conf.template /etc/nginx/templates$
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80