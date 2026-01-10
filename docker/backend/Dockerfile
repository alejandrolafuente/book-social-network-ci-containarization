# BUILD STAGE

# 1. precisamos da imagem base
FROM maven:3.8.7-openjdk-18 AS build

# 2. definir o diretorio de trabalho
WORKDIR /build

# 3. copia o pom.xml para o diretorio build
COPY pom.xml .

# 4. instalar as dependencias, mesmo de maneira off line
RUN mvn dependency:go-offline

# ** 5. copiar nosso dir mais importante, src, para /build/src? 
COPY src ./src

# 6. cria o diretorio .target
RUN mvn clean package -DskipTests

# ----------------------------------------------------------------------------------

# RUNTIME STAGE

# 7. aqui queremos RODAR  a aplicacao, para rodar qqer aplicacao java precisa do jdk

FROM amazoncorretto:17

# precisamos passar alguns argumentos quando fazemos o build da imagem
ARG PROFILE=dev
ARG APP_VERSION=1.0.1

# 8. precisamos copiar o built package, o build jar file para /app
WORKDIR /app

# 9. COPY --from=build se refere a todo o primeiro trecho acima do build
COPY --from=build /build/target/book-network-*.jar /app/

# Extract the JAR version
#RUN APP_VERSION=$(ls /app | grep *.jar | awk 'NR==2{split($0,a,"-"); print a[3]}' | awk '{sub(/.jar$/,"")}1')\
 #   && echo "Building container with BSN v-$version"

# 10. a porta vem do application-dev.yml!
EXPOSE 8088

# 11. variaveis de ambiente pro bd e pra app em .resources/application-dev.yml
# usar os nomes definidos no docker-compose!
ENV DB_URL=jdbc:postgresql://postgres-sql-bsn:5432/book_social_network
ENV ACTIVE_PROFILE=${PROFILE}
ENV JAR_VERSION=${APP_VERSION}
ENV EMAIL_HOSTNAME=missing_host_name
ENV EMAIL_USER_NAME=missing_user_name
ENV EMAIL_PASSWORD=missing_password

CMD java -jar -Dspring.profiles.active=${ACTIVE_PROFILE} -Dspring.datasource.url=${DB_URL}  book-network-${JAR_VERSION}.jar
