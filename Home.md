**# Controle Financeiro Pessoal**

Para fazer o controle de versão do software e armazená-lo no ___github___ a primeira etapa a ser feita é acessar o site github.com e criar um repositório para o projeto. No nosso exemplo o nome deste repositório será "controlefinanceiropessoal".

![Criar projeto github](https://github.com/RobertsonWeb/controlefinanceiropessoal/Tela1.jpeg)

O projeto será público
Cria-se um diretório no hd
Dentro do diretório criado executar os comando sugeridos pelo github no terminal
O arquivo .gitignore não envia para o repositório os arquivos que foram especificados no gitignore
venv
.DS_Store //Arquivo do Mac OS
*.pyc

Dentro do diretório criar uma virtualenv com o comando:
virtualenv venv

Para tornar ativa a virtualenv source venv/bin/activate

Instalar a última versão do Django com o comando:
pip install Django

Será utilizado bootstrap como framework para o front-end do site. A biblioteca bootstrap3 do Python facilita o desenvolvimento com o uso de framework. Para instalar a biblioteca no Python usa-se o comando:
pip install django-bootstrap3

O comando pip freeze lista todas as bibliotecas que estão instaladas no ambiente virtual (virtualenv)
. O arquivo requirements armazena o nome das bibliotecas que devem ser instaladas no ambiente.

pip freeze > requirements.txt

adicionar arquivos para enviar ao git: git add .
git commit -m "Add. requirements.txt" - rótulo da alteração no git"
git push origin master - envia os arquivos para o servidor remoto git
git status mostra a situação atual do controle no git 

