FROM node:latest
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
RUN rm package*.json

COPY public ./public
COPY app.js ./app.js
COPY input.tex ./input.tex

RUN apt-get update && apt-get install -y --no-install-recommends texlive-latex-extra texlive-fonts-recommended && rm -rf /var/lib/apt/lists/*
RUN mkdir mycv && chown node:node mycv

EXPOSE 4444
USER node 
CMD [ "node", "app.js" ]
