# 1.1.1
FROM node:17.0-alpine3.14
# → Imatge base: Node.js 17 sobre Alpine Linux (distribució molt lleugera)

# 1.1.2
WORKDIR /app
# → Defineix el directori de treball dins del contenidor.
#   Tot el que fem a partir d’aquí passa dins /app.

# 1.1.3
COPY package*.json ./
# → Copia package.json i package-lock.json (si existeix).
#   És útil per aprofitar la cache de Docker i només reinstal·lar
#   dependències quan aquests fitxers canvien.

# 1.1.4 instal·lar npm i dependències
RUN apk add --no-cache npm=7.17.0-r0 \
    && npm install
# → Instal·la una versió específica de npm des del repositori Alpine.
# → Després executa "npm install" per instal·lar les dependències
#   definides a package.json.

# 1.1.5 app.js
COPY app.js ./
# → Copia l’arxiu principal de la teva aplicació Node.js cap al contenidor.

# 1.1.6 vistes i favicon
RUN mkdir -p views
# → Crea el directori /app/views si no existeix.

COPY index.pug favicon.ico ./views/
# → Copia la vista principal i el favicon dins del directori views.

# 1.1.7 Expose port 80
EXPOSE 80
# → Indica que el contenidor utilitzarà el port 80.
#   (No obre el port a l'host, només documenta el port intern.)

# 1.1.8 Comanda de run
CMD ["node", "app.js"]
# → Comanda que s’executa quan el contenidor arrenca.
#   Llança l’aplicació Node.js.

