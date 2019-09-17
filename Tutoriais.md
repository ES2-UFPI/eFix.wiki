# Front-end
# Preparação do ambiente
## Ambiente Windows
## Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Node e o Python 2; bem como, o gerenciador de pacotes Chocolatey.

## Chocolatey
Para instalar o Node no Windows utilizaremos o gerenciador de pacotes do Windows, o Chocolatey. Que possibilita instalar dependências e ferramentas no sistema através de linha de comando.

Abra o Prompt de Comando ou PowerShell como Adminstrador utilizando Windows + X.

foto

Caso tenha escolhido prompt de comando:
$ @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

Caso tenha escolhido powershell
$ Get-ExecutionPolicy

Se aparecer como retorno a palavra "restricted", execute o próximo passo em seu terminal, caso não apareça, pule para o passo seguinte.

$ Set-ExecutionPolicy AllSigned

Use este comando para instalar o Chocolatey:

$ Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

Agora, verifique se o Chocolatey foi instalado com sucesso digitando no terminal:

$ choco

## Instalando o Node.
$ choco install -y nodejs.install

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.
# Ambiente Linux
## Configurando Ambiente
Para configurar o ambiente no Linux instalaremos 2 dependências: Node e o Python 2.

## Instalando o Node.
$ sudo apt install nodejs

Em seguida será necessário instalar o gerenciador de pacotes do Node, o npm, por meio do seguinte comando:

$ sudo apt install npm

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.
# Ambiente macOS
## Configurando Ambiente
Para configurar o ambiente no macOS instalaremos 2 dependências: Node e o python 2; bem como o gerenciador de pacotes Homebrew.

## Instalando Homebrew
O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Instalando o Node.
Com o Homebrew já instalados usaremos ele para instalar o Node, com o seguinte comando:

$ brew install node

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.
## Hello, World!
A criação de um projeto Expo e execução do mesmo é feita de forma similar em todos os tipos de sistemas operacionais listados acima.

No seu terminal de preferência digite o comando a seguir, ele cria um projeto Expo em uma pasta com o nome especificado depois de "init", que também será seu apelido.
$ expo init nome-projeto

Em seguida o CLI perguntará qual o Template desejado para o projeto, selecionaremos o "blank" já que é um template limpo.

O próximo passo é digitar um Nome de Exibição para o app.

Por último, será perguntado se deseja usar o Yarn para instalar as dependências do projeto (o Yarn, assim como o npm, é um gerenciador de dependências). Se o Yarn já estiver instalado em sua máquina você pode usá-lo se quiser. Se não tiver o Yarn, ou não quiser usá-lo selecione "n".

Com o projeto já criado e as dependências já instaladas, acesse a pasta do projeto e rode-o, seguindo os comando abaixo:

$ cd nome-projeto $ expo start

Será aberta uma página no seu navegador com o QR Code que você pode usar para executar o Expo no seu celular, para isso é necessário baixar o aplicativo Expo disponível na Play Store e na App Store. Também é possível executar o aplicativo nos simuladores do Android e do iOS, no entanto preferimos usar um aparelho físico.

Com o aplicativo baixado no seu aparelho, basta abri-lo, ler o QR Code e o aplicativo começará a carregar no seu celular.

Para parar a execução volte ao terminal e use o atalho Ctrl + C, ou feche-o.

## Persistência
O React Native provê um sistema de armazenamento assíncrono, não criptografado e chave-valor, o AsyncStorage. Para usá-lo basta fazer a seguinte importação no arquivo que você deseja fazer a persistência de dados:

$ import { AsyncStorage } from 'react-native';

O AsyncStorage possui uma gama de comandos que permite persistir dados e consultar aqueles já gravados. A persistência funciona com a passagem de uma chave e o seu respectivo valor (ambos Strings). Veja alguns exemplos de uso desses métodos.

$ AsyncStorage.setItem('@chave', 'Eu gostaria de salvar isso.');

Salva a mensagem (segundo parâmetro) com a chave '@chave' que pode ser usada para consulta depois.

$ const value = await AsyncStorage.getItem('TAREFAS');

Consulta o valor associado a chave 'TAREFAS'.

$ AsyncStorage.removeItem('lista');

Deleta o item sob a chave 'lista' do armazenamento.

# Back-end