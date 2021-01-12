## 1.1 - Apresentações Iniciais

Olá Prezados!

Para esse projeto foram usados as seguintes ferramentas e frameworks:

Ferramenta | Versão
---------- | ------------
Ubuntu | 18.04
React | ^17.0.1
node | 14.15.3
npm | 6.14.9

As dependências do npm não serão citados aqui.

## 1.2 - Preparar o Ambiente


O modelo atual está usando uma instância local criada pelo próprio npm para poder fazer os próprios testes. Mas caso queira usar algo um pouco mais completo segue alguns links para poder te ajudar nessas configurações:
- [How To Deploy a React Application with Nginx on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-react-application-with-nginx-on-ubuntu-20-04)
- [How To Deploy a React app using Nginx and Ubuntu 18.04](https://dev.to/xarala221/the-easiest-way-to-deploy-a-react-web-application-2l8a)
- [Deploying create-react-app with Nginx and Ubuntu](https://medium.com/@timmykko/deploying-create-react-app-with-nginx-and-ubuntu-e6fe83c5e9e7)
- [How To Serve React Application With NGINX and Docker](https://medium.com/bb-tutorials-and-thoughts/how-to-serve-react-application-with-nginx-and-docker-9c51ac2c50ba)


Para pegar essa versão do node use o [nvm](https://github.com/creationix/nvm). Ele os ajudará a realizar a configuração da versão adequada do node e o npm.

## 1.3 - Ambiente Preparado

Agora com o ambiente configurado e com o projeto já baixado pelo git execute os seguintes comandos na pasta do projeto:

```console
foo@bar:~$ cp .env.example .env
```
**Observação: Já preparei o .env.example para comportar o link das APIs que serão usadas nesse projeto.**

Após copiado execute:

```console
foo@bar:~$ npm install
```

Desse modo já teremos o ambiente configurado para execução.

Caso estejam usando o ambiente local pelo próprio npm conforme citado a cima precisará executar o comando:

```console
foo@bar:~$ npm start
```

Pronto, depois de tudo isso seu sistema estará configurado para uso. Apenas precisará acessar localhost:3000 no navegador para poder ter acesso às telas.