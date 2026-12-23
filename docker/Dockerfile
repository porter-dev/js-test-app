# Development environment
# -----------------------
FROM node:22.24.0
WORKDIR /webpack

COPY package*.json ./

RUN npm install

ENV NODE_ENV=development
ARG SPONSOR

COPY . ./

CMD node index.js