FROM node:lts-alpine AS build

WORKDIR /app

COPY package*.json .
RUN npm install

COPY . .
RUN npm run build

# Serves the website using Nginx
FROM nginx:1.29-alpine

COPY --from=build /app/dist /usr/share/nginx/html
