## Configurando Jest

Para rodar os testes utilizaremos o Jest, um runner de testes unitários para JavaScript tido como o padrão.
Para instalar execute
```
npm install   jest --save-dev
```

Crie uma pasta __tests__. Nesta pasta irão nossas suítes de teste que o Jest executará. Crie um arquivo routes.test.js com o seguinte conteúdo:
```
//importa os módulos e aqruivos necessários
const request = require('supertest');
const server = require('../app.js');
const sayTDD = require('../helloJest');

//o que será executado antes de todos os testes
beforeAll(async () => {
   console.log('Iniciando TDD com jest!');
});

//o que será executado após todos os testes
afterAll(() => {
   //o server close irá encerrar nossa aplicação, evitando problemas da porta já estar em uso
server.close();
console.log('servidor fechado');
});


describe('inicio dos testes', () => {
   //descrição do caso de testes
   test('acessa a rota da teste e verifica o conteúdo que é exibido ', async () => {
      //qual a rota que ele deve acessar e qual requisição deve fazer
      const response = await request(server).get('/');
      //qual o status esperado 
      expect(response.status).toEqual(200);
      //se todos esses passos passarem, verifica o conteúdo exibido dentro desta rota
      expect(response.text).toContain('<h1>title: Node Express API</h1>');

   });
```
Agora com o básico feito, vamos criar uma aplicação básica. Crie um arquivo chamado app.js e cole o seguinte código:
```
const http = require('http');

const server = http.createServer()

server.listen(3000);

const express = require('express');

const app = express();
const router = express.Router();

const test = router.get('/', function (req, res, next) {
    res.status(200).send({
        title: "Node Express API",
        version: "0.0.1"
    });
});

app.use('/', test);
```
Agora, adicionando ao seu arquivo package.json na parte de scripts:
```
"scripts": {
    "test": "jest --watchAll"
  },
```
Pronto, o teste será rodado.
