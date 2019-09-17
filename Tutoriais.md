# Front-end
# Preparação do ambiente
## Ambiente Windows
## Configurando Ambiente
Para configurar o ambiente no Windows instalaremos 2 dependências: Node e o Expo; bem como, o gerenciador de pacotes Chocolatey.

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
Para configurar o ambiente no Linux instalaremos 2 dependências: Node e o Expo.

## Instalando o Node.
$ sudo apt install nodejs

Em seguida será necessário instalar o gerenciador de pacotes do Node, o npm, por meio do seguinte comando:

$ sudo apt install npm

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.
# Ambiente macOS
## Configurando Ambiente
Para configurar o ambiente no macOS instalaremos 2 dependências: Node e o Expo; bem como o gerenciador de pacotes Homebrew.

## Instalando Homebrew
O Homebrew é um gerenciador de pacotes para OS X muito famoso e útil. Vamos instalá-lo em nosso sistema como seguinte comando:

$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Instalando o Node.
Com o Homebrew já instalados usaremos ele para instalar o Node, com o seguinte comando:

$ brew install node

Caso possua o Node já instalado em sua máquina, certifique-se que sua versão é superior à 7.