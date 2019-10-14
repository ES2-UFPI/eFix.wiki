A API foi desenvolvida em Node.js e colocada online na Google Cloud Plataform.

## **Realizando Requisições**
O arquivo ´eFix/src/services/API.js´ fornece funções de encapsulamento para realizar as requisições.<br>
Para isso é necessário realizar a importação do arquivo para poder utilizá-las. No cabeçalho do arquivo deve-se inserir<br>
`import api from './src/API';`<br>
Assim as funções estarão visíveis para serem usadas.

## **Metodos da API**
### **getServices()**
o método `getServices()` é um método de acesso assíncrono aos dados contidos no Firebase. Portanto, para utilizá-lo se faz necessário o uso do prefixo `await` antes da chamada do método. Exemplo:<br>
`const response = await api.getServices();`<br>
<br>
#### **Argumentos**
O método não recebe nenhum argumento.<br>
#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por suas vez um representam um serviço específico com todos os seus dados.