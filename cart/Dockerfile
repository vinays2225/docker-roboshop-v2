FROM node:24.23.0
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install
EXPOSE 8080
CMD ["node", "server.js"]