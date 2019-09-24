Guias de configuração de ambiente

- [MacOS](https://github.com/ES2-UFPI/eFix/wiki/MacOS)
- [Linux](https://github.com/ES2-UFPI/eFix/wiki/Linux)
- [Windows](https://github.com/ES2-UFPI/eFix/wiki/Windows)

## Persistência
O React Native provê um sistema de armazenamento assíncrono, não criptografado e chave-valor, o AsyncStorage. Para usá-lo basta fazer a seguinte importação no arquivo que você deseja fazer a persistência de dados:

>$ import { AsyncStorage } from 'react-native';

O AsyncStorage possui uma gama de comandos que permite persistir dados e consultar aqueles já gravados. A persistência funciona com a passagem de uma chave e o seu respectivo valor (ambos Strings). Veja alguns exemplos de uso desses métodos.

>$ AsyncStorage.setItem('@chave', 'Eu gostaria de salvar isso.');

Salva a mensagem (segundo parâmetro) com a chave '@chave' que pode ser usada para consulta depois.

>$ const value = await AsyncStorage.getItem('TAREFAS');

Consulta o valor associado a chave 'TAREFAS'.

>$ AsyncStorage.removeItem('lista');

Deleta o item sob a chave 'lista' do armazenamento.

# Back-end