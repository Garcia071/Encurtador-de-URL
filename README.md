# Url Shortener

Esse projeto é uma API REST desenvolvida em [Java](https://www.java.com/). É uma solução para um [Desafio](https://github.com/backend-br/desafios/blob/master/url-shortener/PROBLEM.md) do [Backend-Br](https://backend-br.com/).
O objetivo é criar uma aplicação que recebe uma URL, gera uma versão encurtada e, ao acessá-la, redireciona para o domínio original.

### Tecnologias Utilizadas

* [Java](https://www.java.com/)
* [Spring Boot](https://spring.io/projects/spring-boot)
* [Maven](https://maven.apache.org/)
* [MongoDB](https://www.mongodb.com/)
* [Docker](https://www.docker.com/)
* [Postman](https://www.postman.com/)

## Como Rodar o Projeto ✅

### 1. Clone o repositório

### 2. Execute o contêiner com a imagem do MongoDB:

```bash
docker-compose up
```
Ou inicie manualmente pelo Docker Desktop.

### 3. Crie a conexão no MongoDB usando o [MongoDB Compass](https://www.mongodb.com/products/tools/compass)

### 4. Execute a aplicação e verifique se o Spring Boot está funcionando normalmente.

### 5. Utilize o [Postman](https://www.postman.com) ou outro API Client para fazer um POST no endpoint:
```bash
http://localhost:8080/shorten-url
```

### 6. No Body da requisição, adicione:
```json
{
  "url": "AquiInsiraAUrlDesejada"
}
```
Para finalmente obter a URL encurtada. 

Ela ficará ativa por certa de 1 minuto, mas é possível aumentar o tempo fazendo uma pequena alteração no código. Na linha 35 da classe UrlController, basta alterar o 1 pelo valor desejado
```java
LocalDateTime.now().plusMinutes(1)
```

## ⚠️ Problemas Enfrentados

A fim de garantir segurança e integridade aos dados, a ideia inicial era que a conexão com o mongoDB tivesse usuário e senha. 
Porém, enfrentei um erro ao tentar criar a conexão e até agora não consegui solucionar, tendo que criar sem autenticação.<br><br>


## ⏭️ Próximos Passos

### 1° Fazer deploy da aplicação na nuvem AWS

Na minha visão, uma das limitações desse projeto, é a limitação tempo em que o link permanece ativo. Concluindo essa etapa, será possível mantê-lo ativo por um tempo bem maior.

### 2° Construir funcionalidade que permite a visualização das estatísticas de acesso ao link.

Para mim essa é a principal função de um encurtador de links, após conseguir deixar a aplicação rodando na nuvem, construir uma parte visual mesmo que bem simples, faria com que essa aplicação passasse a ter mais utilidade para o uso publico. 
