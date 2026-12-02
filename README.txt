TIME ATTACK - projecte final (Prototips 1, 2 i 3)

1. Obre una terminal dins de la carpeta del projecte Vue.
2. Instal·la les dependències:
   npm install
   npm install pinia vue-router bootstrap socket.io-client

3. Backend del professor:
   git clone https://github.com/alvaroph/backend_TIME_ATTACK.git
   cd backend_TIME_ATTACK
   docker compose up --build -d

4. Comprova el backend al navegador:
   http://localhost:3000/health

5. Torna a la carpeta del projecte Vue i inicia Vite:
   npm run dev

IMPORTANT:
- El fitxer .env configura el servidor a http://localhost:3000.
- Si el backend és en un altre ordinador, canvia localhost per la seva IP.
- Després de canviar .env, atura i torna a iniciar npm run dev.
- L'historial de Pinia es manté mentre l'aplicació està oberta; en refrescar la pàgina es reinicia.
- La classificació global la guarda el servidor mentre el contenidor continua funcionant.
