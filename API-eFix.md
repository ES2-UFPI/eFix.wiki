A API foi desenvolvida em Node.js e posta online na Google Cloud Plataform.

## **Realizando Requisições**
O arquivo `eFix/eFix/src/services/API.js` fornece funções de encapsulamento para realizar as requisições.<br>
Para isso é necessário realizar a importação do arquivo para poder utilizá-las. No cabeçalho do arquivo deve-se inserir<br>
`import api from './services/API';`<br>
Isto supondo que o arquivo no qual está sendo feita a importação se encontra na pasta `eFix/eFix/src/`<br>
Assim as funções estarão visíveis para serem usadas.<br>
<br>
Os métodos da API são de acesso assíncrono aos dados contidos no Firebase. Portanto, para utilizá-los se faz necessário o uso do prefixo `await` antes da chamada do método. Exemplo:<br>
`const response = await api.getServices();`


## **Metodos da API**
### **getServices()**
Recupera todos os serviços cadastrados.
#### **Argumentos**
O método não recebe nenhum argumento.

#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam um serviço específico com todos os seus dados.
O método retorna um um erro caso seja impossível realizar a recuperação dos serviços.
]
### **getServicesByCategory()**
Retorna todos os serviços de uma categoria específica.

#### **Argumentos**
O método recebe como argumento uma *String* com o nome da categoria que deve ser retornada.<br>
#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam um serviço específico com todos os seus dados.
O método retorna um um erro caso seja impossível realizar a recuperação dos serviços.

### **getServicesByCategory()**
Retorna um serviço específico.

#### **Argumentos**
O método recebe como argumento uma *String* com o ID do serviço que deve ser retornado.<br>
#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam um serviço específico com todos os seus dados.<br>
O método retorna um um erro caso seja impossível realizar a recuperação do serviço.

### **getServicesUnderPrice()**
Retorna um serviço específico.

#### **Argumentos**
O método recebe como argumento uma *String* com o valor máximo dos serviços que devem ser retornados.<br>
#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam um serviço específico com todos os seus dados.<br>
O método retorna um um erro caso seja impossível realizar a recuperação do serviço.

### **createService()**
Cria um serviço novo no banco de dados.

#### **Argumentos**
O método recebe como argumento um *json* contendo os dados do novo serviço. O *json* deve ser o seguinte formato:<br>
```
{
        "categoria": "Jardinagem",
        "descricao": "Aparo sua grama baratinho",
        "id_prestador": "zeca0332",
        "id_servico": "suadh0uhu1uh232ewqeq1",
        "nome": "Aparo de Grama",
        "preco": "20"
}
```

#### **Retorno**
O método retorna um um erro caso seja impossível realizar a criação do serviço.