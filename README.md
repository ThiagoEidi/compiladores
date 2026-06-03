# Trabalhos Compilador
Trabalhos para a construção de um compilador feito em python
> Funciona apenas no linux

#### Grupo
- Thiago Eidi Hamada - 812243

<details>
<summary><strong> Setup do projeto </strong></summary>

#### Dado que você so tem pip 😔
> O python 3.13 deve estar instalado na sua maquina se for seguir esse caminho 
ou baixar via [pyenv](https://github.com/pyenv/pyenv) 

- Criar o ambiente virtual
```bash
python -m venv .venv
```
- Ativar o ambiente virtual
```bash
source .venv/bin/activate
```
- Baixar as dependências do projeto
```bash
pip install .
```
#### Se voce tiver o [uv](https://docs.astral.sh/uv/) 😊
- Basta rodar
```bash
uv sync
```
- Depois entrar no ambiente virtual
```bash
source .venv/bin/activate
```
</details>

<details>
<summary><strong> Analisador léxico </strong></summary>

- Implementação de um analisador léxico para a linguagem LA.
- Ele deve ler um programa-fonte e produzir uma lista de tokens identificados.
#### Como rodar:
- Entra no ambiente virtual
```bash
source .venv/bin/activate
```
- Depois executa o comando corretor automático passando os respectivos diretórios
```bash
java -jar compiladores-corretor-automatico-1.0-SNAPSHOT-jar-with-dependencies.jar "compilador lexical" gcc temp casos-de-teste "811455, 802534, 811797" t1
```
- O output será gerado no diretório `temp/`

- Caso queria rodar o CLI normalmente basta rodar
```bash
compilador lexical <input_file> <output_file>
```
</details>

<details>
<summary><strong> Analisador Sintático </strong></summary>

- Implementação de um analisador sintático para a linguagem LA.
- Ele deve ler um programa-fonte e produzir uma mensagem caso encontre um erro
#### Como rodar:
- Entra no ambiente virtual
```bash
source .venv/bin/activate
```
- Depois executa o comando corretor automático passando os respectivos diretórios
```bash
java -jar compiladores-corretor-automatico-1.0-SNAPSHOT-jar-with-dependencies.jar "compilador syntactical" gcc temp casos-de-teste "811455, 802534, 811797" t2
```
- O output será gerado no diretório `temp/`

- Caso queria rodar o CLI normalmente basta rodar
```bash
compilador syntactical <input_file> <output_file>
```
</details>

<details>
<summary><strong> Analisador Semântico </strong></summary>

- Implementação de um analisador semântico para a linguagem LA.
- Ele deve ler um programa-fonte e produzir uma mensagem caso encontre um erro
#### Como rodar:
- Entra no ambiente virtual
```bash
source .venv/bin/activate
```
- Para corrigir o T3 execute o comando corretor automático passando os respectivos diretórios
```bash
java -jar compiladores-corretor-automatico-1.0-SNAPSHOT-jar-with-dependencies.jar "compilador semantical" gcc temp casos-de-teste "811455, 802534, 811797" t3
```

- Para corrigir o T4 execute o comando corretor automático passando os respectivos diretórios
```bash
java -jar compiladores-corretor-automatico-1.0-SNAPSHOT-jar-with-dependencies.jar "compilador semantical" gcc temp casos-de-teste "811455, 802534, 811797" t4
```

- O output será gerado no diretório `temp/`

- Caso queria rodar o CLI normalmente basta rodar
```bash
compilador semantical <input_file> <output_file>
```
</details>

<details>
    <summary><strong> Gerador de Código </strong></summary>

- Implementação de um gerador de codigo em C para a linguagem LA.
- Ele deve ler um programa-fonte e um codigo compilável para gcc
#### Como rodar:
- Entra no ambiente virtual
```bash
source .venv/bin/activate
```
- Para corrigir o T5 execute o comando corretor automático passando os respectivos diretórios
```bash
java -jar compiladores-corretor-automatico-1.0-SNAPSHOT-jar-with-dependencies.jar "compilador codegen" gcc temp casos-de-teste "811455, 802534, 811797" t3
```

- O output será gerado no diretório `temp/`

- Caso queria rodar o CLI normalmente basta rodar
```bash
compilador codegen <input_file> <output_file>
```
</details>

