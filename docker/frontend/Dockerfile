# ATENCAO: eh um pouco doferente do que construir  uma imagem do server!

# 1. definir imagem base e seu nome
FROM node:16 as build-stage

WORKDIR /app

# ./ copia para /app!
COPY package*.json ./ 

RUN npm install

COPY . .
# --prod eh argumento!
RUN npm run build --prod

# * IMP: para rodar uma app angular precisamos instalar um servidor web ou
# servidor de proxy reverso!
FROM nginx:alpine

# criamos um arquivo de configuracao para o servidor nginx!
# criamos o arquivo na raiz do projeto angular!
COPY nginx.conf /etc/nginx/nginx.conf

COPY --from=build-stage /app/dist/book-network-ui /usr/share/nginx/html

EXPOSE 80
