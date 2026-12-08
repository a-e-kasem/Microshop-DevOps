FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY src/ ./src/

EXPOSE 3002/tcp

CMD ["npm", "start"]
