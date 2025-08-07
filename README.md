# Guia Definitivo Git e GitHub

## Iniando um Repositório

- 1º Passo - Instalar o Git no computador (Software de 
Versionamento Local)

- 2º Passo - Configurar o Software de Versionamento
    - git config --global user.name "UserName"
    - git config --global user.email "meu@gmail.com"

- 3º Passo - Iniciar o Repositório Local
    - git init (cria o ambiente de versionamento na
    pasta do Projeto)

- 4º Passo - Iniciar o Repositório Online (GitHub)
GIT <-> GITHUB
    - git remote add origin +link do repositório github
    - git remote get-url origin (verificar link)
    - git remote set-url origin + link do repositorio (modificar link)

- 5º Passo - Adicionar meus arquivos ao repositório Local
    - git add +nome_do_arquivo
    - git add . (adicionar todos os arquivos de uma única vez)