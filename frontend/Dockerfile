# NGO - frontend (Vite + React)
# Build context: ngo/frontend
# ---- build stage ----
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# Full URL with the VM IP - the socket client uses this value directly.
ARG VITE_API_URL=http://localhost:3003/api
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build
# ---- runtime stage ----
FROM node:20-alpine
RUN npm i -g serve
COPY --from=build /app/dist /app/dist
EXPOSE 5174
CMD ["serve", "-s", "/app/dist", "-l", "5174"]
