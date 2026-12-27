<div align="center">

# KeyboardGrid

**Clique em qualquer ponto da tela sem tirar as mãos do teclado, no Windows.**

[<img src="midia/baixar.png" alt="Baixar o KeyboardGrid para Windows 10 e 11" height="56">](https://github.com/br-robles/keyboard-grid-app/raw/main/KeyboardGrid.exe)

[<img src="midia/grid.webp" alt="Demonstração do KeyboardGrid: o grid abre sobre a tela, cada tecla aproxima do alvo, um botão é clicado, uma tarefa é marcada e um cartão é arrastado" width="900">](midia/grid.mp4)

<sub>Demonstração montada com o grid da versão 1.0. [Ver o vídeo em qualidade maior](midia/grid.mp4)</sub>

</div>

Aperte <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>K</kbd> e a tela se divide em nove quadrados. Aperte a tecla do quadrado onde está o que você quer, repita até a mira chegar lá e dê <kbd>Enter</kbd>. Costuma levar 3 ou 4 teclas. É grátis e em português.

## O que ele faz

| Com o grid aberto | Para que serve |
|---|---|
| **Números ou letras** | Use o teclado numérico, a fileira de números ou <kbd>Q</kbd> <kbd>W</kbd> <kbd>E</kbd> / <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> / <kbd>Z</kbd> <kbd>X</kbd> <kbd>C</kbd>. O desenho é o mesmo. |
| **Todos os cliques** | Esquerdo, direito, duplo ou só levar o mouse até o ponto. |
| **Arrastar** | Marque o início, leve a mira até o fim e marque de novo. |
| **Rolar** | A página embaixo da mira sobe e desce sem fechar o grid. |
| **Ajuste fino** | As setas deslizam o grid, e com <kbd>Ctrl</kbd> ele anda 1 pixel por vez. |
| **Mais de um monitor** | <kbd>Tab</kbd> leva o grid para o próximo. |

Você troca as teclas, as cores, o tema e a animação, e vê o resultado na hora.

<img src="midia/uso.jpg" alt="O grid aberto sobre uma lista de tarefas, depois da primeira tecla" width="49%"> <img src="midia/ajustes.jpg" alt="Janela de configurações, com as teclas de cada ação e a amostra do grid" width="49%">

## Instalar

1. **[Baixe o KeyboardGrid](https://github.com/br-robles/keyboard-grid-app/raw/main/KeyboardGrid.exe)** e guarde o `KeyboardGrid.exe` em um lugar fixo, como uma pasta KeyboardGrid em Documentos. É só esse arquivo, sem instalador. O Edge pode segurar o download por ser um arquivo pouco baixado: abra as opções dele na lista de downloads e escolha manter.
2. Abra o `KeyboardGrid.exe`. O Windows pode avisar que não reconhece o programa, porque ele não tem assinatura digital: clique em **Mais informações** e em **Executar assim mesmo**.
3. Aperte <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>K</kbd> e o grid aparece.

Quando sair versão nova, o KeyboardGrid avisa e atualiza com um clique. Quem baixou a 1.0.0 precisa baixar mais esta vez por aqui.

## Atalhos

| Atalho | O que faz |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>K</kbd> | Abre e fecha o grid |
| <kbd>1</kbd> a <kbd>9</kbd>, ou <kbd>Q</kbd> <kbd>W</kbd> <kbd>E</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> <kbd>Z</kbd> <kbd>X</kbd> <kbd>C</kbd> | Entra no quadrado |
| <kbd>G</kbd> | Troca entre números e letras |
| <kbd>Enter</kbd> | Clique esquerdo |
| <kbd>K</kbd> | Clique duplo |
| <kbd>L</kbd> | Clique direito |
| <kbd>H</kbd> | Só move o mouse |
| <kbd>O</kbd> | Marca o início e o fim de um arraste |
| <kbd>Page Up</kbd> e <kbd>Page Down</kbd> | Rola a página embaixo da mira |
| Setas | Deslizam o grid. Com <kbd>Ctrl</kbd>, 1 pixel por vez |
| <kbd>Espaço</kbd> | Volta ao último ponto usado |
| <kbd>Tab</kbd> e <kbd>Shift</kbd> + <kbd>Tab</kbd> | Próximo monitor e anterior |
| <kbd>Backspace</kbd> ou <kbd>'</kbd> | Volta um nível |
| <kbd>Esc</kbd> | Fecha sem fazer nada |

Fora os números, as letras do grid e as setas, tudo pode ser trocado, e cada ação aceita até 4 teclas. Clique no ícone do grid ao lado do relógio e escolha **Configurações**.

## Perguntas

<details><summary><b>Deixa o computador lento?</b></summary><br>Não. Com o grid fechado, ele usou cerca de 1 MB de memória nos testes e nada do processador. O programa inteiro tem uns 500 KB.</details>

<details><summary><b>Ele grava o que eu digito?</b></summary><br>Não. O programa só escuta o teclado enquanto o grid está aberto e não grava as teclas. Seus ajustes ficam só no seu computador, em <code>%APPDATA%\KeyboardGrid</code>. A internet é usada apenas para buscar versão nova aqui no GitHub, e dá para desligar isso no menu do ícone ao lado do relógio.</details>

<details><summary><b>O antivírus reclamou. E agora?</b></summary><br>Alguns antivírus estranham programas que escutam o teclado e não têm assinatura digital. Confira se você baixou por esta página. Para ter certeza de que o arquivo é o mesmo, rode <code>Get-FileHash KeyboardGrid.exe</code> no PowerShell e compare com o <code>sha256</code> do arquivo <a href="versao.txt">versao.txt</a>.</details>

<details><summary><b>O atalho não abre o grid.</b></summary><br>Outro programa pode estar usando a mesma combinação. Nesse caso o KeyboardGrid tenta <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>K</kbd> e mostra um aviso. Você escolhe outro atalho em <b>Configurações</b>.</details>

<details><summary><b>O clique não funciona em um programa.</b></summary><br>Se o programa foi aberto como administrador, o Windows não deixa o KeyboardGrid clicar nele. Abra o KeyboardGrid como administrador também.</details>

<details><summary><b>Como eu removo?</b></summary><br>Em <b>Configurações</b>, deixe "Abrir o app" em "Só quando eu abrir". Depois clique no ícone ao lado do relógio, escolha <b>Sair</b> e apague o <code>KeyboardGrid.exe</code>. Para apagar também os ajustes, apague <code>%APPDATA%\KeyboardGrid</code>.</details>

## Créditos

O [Neru](https://github.com/y3owk1n/neru) e o [mousemaster](https://github.com/petoncle/mousemaster) inspiraram este programa. O código foi escrito do zero, e as bibliotecas usadas estão em [LICENCAS-DE-TERCEIROS.txt](LICENCAS-DE-TERCEIROS.txt).

O KeyboardGrid é gratuito para uso pessoal e no trabalho, e é oferecido sem garantia.

## Me paga um cafezinho?

O KeyboardGrid é grátis. Se ele poupou umas idas da sua mão até o mouse, um Pix de qualquer valor ajuda a manter o projeto.

<div align="center">

<img src="midia/cafezinho.png" alt="QR Code do Pix para apoiar o KeyboardGrid" width="300">

</div>

No celular, copie o código e cole em **Pix copia e cola**, no app do seu banco:

```
00020126580014br.gov.bcb.pix013699c29331-132f-437a-a38d-4e2c5f2834ca5204000053039865802BR5906ROBLES6006BRASIL62070503***6304315E
```
