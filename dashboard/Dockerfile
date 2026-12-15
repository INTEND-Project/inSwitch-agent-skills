# Build stage
FROM node:20-alpine AS build

WORKDIR /app

COPY package.json yarn.lock* ./
RUN yarn install --frozen-lockfile || yarn install

COPY . .
ARG VITE_API_BASE_URL=http://localhost:8085
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
RUN yarn build

# Serve stage
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8086

CMD ["nginx", "-g", "daemon off;"]
