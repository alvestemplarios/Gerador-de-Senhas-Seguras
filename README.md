🔐 Gerador de Senhas Seguras em Python

Projeto simples desenvolvido em Python para gerar senhas fortes e aleatórias utilizando diferentes tipos de caracteres.

Este projeto foi criado com o objetivo de praticar programação em Python e demonstrar conceitos básicos de segurança da informação.

📌 Objetivo do Projeto

O objetivo deste projeto é gerar senhas seguras automaticamente, combinando:

Letras maiúsculas

Letras minúsculas

Números

Caracteres especiais

Isso ajuda a criar senhas difíceis de serem descobertas por ataques de força bruta.

⚙️ Tecnologias Utilizadas

Python 3

Biblioteca padrão random

Biblioteca padrão string

📂 Estrutura do Projeto

password-generator-python
│
├── password_generator.py
└── README.md

💻 Código do Gerador de Senhas

import random
import string

tamanho = int(input("Digite o tamanho da senha: "))

caracteres = string.ascii_letters + string.digits + string.punctuation

senha = ""

for i in range(tamanho):
    senha += random.choice(caracteres)

print("Senha gerada:", senha)

▶️ Como Executar

Clone o repositório

git clone https://github.com/SEU-USUARIO/password-generator-python.git

Entre na pasta do projeto

cd password-generator-python

Execute o programa

python password_generator.py

📊 Exemplo de Execução

Digite o tamanho da senha: 12

Senha gerada: A#9k!2Lp$8Qa

🔐 Por que usar senhas fortes?

Senhas fracas são um dos principais motivos de invasões em sistemas.Uma senha forte deve conter:

no mínimo 8 a 12 caracteres

mistura de letras, números e símbolos

não usar palavras comuns ou informações pessoais

👨‍💻 Autor

*** Julio Cesar Alves de Oliveira ***

Estudante de tecnologia, redes de computadores e segurança da informação.

🚀 Melhorias Futuras

Algumas melhorias possíveis para o projeto:

Permitir escolher tipos de caracteres

Gerar múltiplas senhas

Salvar senhas em arquivo

Criar interface gráfica

Criar versão web

📚 Aprendizados

Este projeto ajuda a praticar:

manipulação de strings

geração de números aleatórios

uso de bibliotecas padrão do Python

conceitos básicos de segurança digital

⚠️ Aviso

Este projeto tem finalidade educacional para estudo de programação e segurança da informação.
