Os seguintes Padrões de Projeto (Design Patterns) foram utilizados no desenvolvimento do eFix, segue uma breve descrição dos padrões e como foram implementados no desenvolvimento.

## Singleton
O Singleton é uma padrão criacional extremamente simples e útil que especifica que para uma classe deve existir apenas uma instância de objeto dela que será usada em toda a aplicação, definindo assim um ponto central de acesso a essa instância.

Exemplo de um Singleton em Java:
```
public class Singleton {
	private static Singleton instancia;

	private Singleton() {
	}

	public static synchronized Singleton obterInstancia() {
		if (instancia == null) {
			instancia = new Singleton();
		}
		return instancia;
	}
}
```
Suas principais vantagens são que ele proporciona um maior controle de acesso às propriedades e métodos da classe em questão e que reduz o consumo de memória, por estabelecer que exista apenas uma instância de tal classe. Uma desvantegem é que com ele não é possível inibir o acesso a essa classe, já que qualquer parte do código pode obter sua instância e ganhar acesso aos dados.

No eFix esse padrão foi implementado pela API, pois ela possui apenas uma instância tratada no arquivo API.js e pode ser acessada dessa forma por qualquer parte do código, centralizando em si todas as requisições a serem feitas para se comunicar com o banco de dados.