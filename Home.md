Welcome to the MicrosevicesJavaSpring wiki!


https://www.youtube.com/watch?v=ZnECi2gatMs&t=1133s

O que precisa pra rodar o projeto:

JDK 17
bases criadas no PGadmin ms-email
ms-user

curl do postman pra fazer a requisição do cadastro de usuários:

curl --location 'http://localhost:8081/users' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Marina",
    "email": "teste@teste.com.br"
}'