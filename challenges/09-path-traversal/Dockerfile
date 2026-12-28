FROM node:latest
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
RUN rm package*.json

COPY public ./public
COPY names ./names
COPY flag.txt ./flag.txt
COPY server.js ./server.js

EXPOSE 3000
USER node 
CMD [ "node", "server.js" ]
