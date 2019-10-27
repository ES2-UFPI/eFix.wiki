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

### **getServicesByCategory()**
Retorna todos os serviços de uma categoria específica.

#### **Argumentos**
O método recebe como argumento uma *String* com o nome da categoria que deve ser retornada.<br>
#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam um serviço específico com todos os seus dados.
O método retorna um um erro caso seja impossível realizar a recuperação dos serviços.

### **getServicesById()**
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

### **getServicesSearch()**
Retorna todos os serviços que contenham no nome as palavras informadas. Palavras com menos de 3 caracteres são desconsideradas.

#### **Argumentos**
O método recebe como argumento uma *String* com as palavras que o nome do serviço deve ter para ser retornado.<br>
#### **Retorno**
O método retorna um *json* com um único campo chamado "servicos" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam um serviço específico com todos os seus dados.
O método retorna um um erro caso seja impossível realizar a recuperação dos serviços.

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

### **createCategory()**
Cria uma categoria com os dados fornecidos no banco de dados.
#### **Argumentos**
O método recebe um *json* contendo os dados da nova categoria como argumento.

```
{
    "id": "c001",
    "nome": "Encanador"
}
```
#### **Retorno**
O método retorna um um erro caso seja impossível realizar a criação da categoria.

### **getCategories()**
Recupera todos as categorias cadastradas.
#### **Argumentos**
O método não recebe nenhum argumento.

#### **Retorno**
O método retorna um *json* com um único campo chamado "categorias" que tem como valor um array contendo um *json* por elemento, sendo estes por sua vez representam uma categoria específica com todos os seus dados.
```
"categorias": {
    [
    {
        "id": "c001",
        "nome": "Encanador"
    },
    {
        "id": "c002",
        "nome": "Eletricista"
    }
    ]
}
```

### **updateCategoryName()**
Atualiza o nome de uma categoria.
#### **Argumentos**
O método recebe um *json* no formato demonstrado contendo o novo nome e o id original como argumento.

#### **Retorno**
O método retorna um um erro caso seja impossível realizar a criação da categoria.

### **deleteCategory()**
Deleta uma categoria.
#### **Argumentos**
O método recebe um *json* no formato demonstrado representando a categoria a ser deletada como argumento.

#### **Retorno**
O método retorna um um erro caso seja impossível realizar a criação da categoria.