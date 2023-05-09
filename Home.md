## Caderno Phyton

***

## Novo Tec 24/04/2023
***

`print("Olá Mundo")`

***
 No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version`

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digitar python:
`python`

Para sair do prompt do python digitar:

`exit()`
***


`identação if` 5>2:

**TAB** print("cinco é maior que 2")

Quando aplicar utilizar o número por extenso para que não de erro.
***

## 2 - Exercicios de Programação
1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números

respostas:https://github.com/KAUAN7CR7/Caderno-Python/blob/main/multiplicador.py

***

Questões:

3.1 - O que é RENPY?

R:O Ren'Py pode ser considerado uma engine para a criação de Visual Novels baseado em Python. Ele permite que você use imagens, músicas e palavras para contar sua história, além de elementos de programação para criar fluxos, enredo e outros elementos que podem agregar a sua VN

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R:Para instalar, basta descompactar o arquivo para uma pasta de seu computador, e executar o software clicando no executável conforme a versão do seu sistema, e a tela principal do programa já será exibida, permitindo acesso a todas as funcionalidades do programa.O Ren'Py Visual Novel Engine é um motor de jogo open source que facilita a criação de visual novels, uma forma de narrativa mediada pelo computador.

3.3 - Qual o comando para criar um novo personagem?

R:define e = Character("gigiboia")



3.4 - Como exibir a fala do personagem?

R:Define letra(e) e as "no começo da frase e no final da frase"

***
4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

s "Sure, but what's a "visual novel?""

menu:

"It's a videogame.":
    jump game

"It's an interactive book.":
    jump book
label game:

m "It's a kind of videogame you can play on your computer or a console."

jump marry
label book:

m "It's like an interactive book that you can read on a computer or a console."

jump marry
label marry:

"And so, we become a visual novel creating duo."

***

5 - Exercícios Python 5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

nome=input("Qual seu nome?")

print("Seja bem vindo", nome)

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9).

f=input ("Qual a temperatura em °F?")

x=float(f)

print (x)

C= 5 * (x-32) /9

print(C)

5.3 - Faça um programa que peça para o usuário digitar uma letra e verifique se a letra é vogal ou consoante

letrinha=input("Digite uma letra: \n")

if letrinha=="a":

print("Você digitou uma vogal")

elif letrinha=="e":

print("Vovê digitou uma vogal")

elif letrinha=="i":

print("Você digitou uma vogal")

elif letrinha=="o":

print("Você digitou uma vogal")

else:

print("Você digitou uma consoante")

Footer
