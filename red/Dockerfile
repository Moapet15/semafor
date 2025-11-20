# 1.1.1
FROM node:17.0-alpine3.14

# 1.1.2
WORKDIR /app

# 1.1.3
COPY package*.json ./

# 1.1.4 instal·lar npm i dependències
RUN apk add --no-cache npm=7.17.0-r0 \
    && npm install

# 1.1.5 app.js
COPY app.js ./

# 1.1.6 vistes i favicon
RUN mkdir -p views
COPY index.pug favicon.ico ./views/

# 1.1.7 Expose port 80
EXPOSE 80

# 1.1.8 Comanda de run
CMD ["node", "app.js"]
