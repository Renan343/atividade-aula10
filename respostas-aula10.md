# atividade-aula10
https://drive.google.com/file/d/1cRqTf_ZLgyJLh-N-fGFcmTS67teuEFoy/view

## 1
para border-content:

240 + 20.(2) + 4.(2) + 12.(2) = 312

padding, border e maargin respectivamente

para border-box:

240 - 20.(2) - 8.(2) + 12.(2) = 264

padding, border e maargin respectivamente

## 3

Tamanho da raiz, 20px

padding em: 20px

padding rem: 16px

Tamanho da raiz, 24px

padding em: 24px

padding rem: 16px

## 4 

pai: altura de 18px

filho: 120px de largura e 80px de altura

Para evitar referencias ciruclares (elemento x pega 50% da altura de elemento y que pega 50% da altura de elemento x, gerando um erro). O max width 100% faz com que ele respeite os limites da caixa, evitando que ele saia dela mesmo se a largura for menor da estipulada (240px)

## 5

Overflow: hidden - faz com que o conteúdo que ultrapassa a largura definida seja omitido, porem é possivel transformar ainda esse elemento em uma ciaxa de rolagem por meio de outras adições, como javascript

Overflow: clip - também omite o conteúdo que ultrapassa o limite, porém garante a flexibilidade de edição/alteração para uma caixa com rolagem como o hidden, já que o texto é cortado de vez, e não ocultado

## 6

B reserva espaço em relative e static, já em absolute sai do fluxo e não reserva espaço. Quando absoluto, sua referência é o bloco mais próximo

## 7

A função de referencia relativa estabelece o bloco container de referência para o selo, mantendo cada um preso ao canto superior direito de seus cartoes, sem interferir com outros elementos. Já o espaço reservado pelo padding busca criar uma area livre para acomodar o selo

## 10

Efeito sobre as linhas de texto: float: remove a figura do fluxo normal de bloco em parte e faz as linhas subsequentes contornarem-a por meio de sua lateral direita

Afastamento do parágrafo final: clear: exige que o paragrafo fique abaixo de qualquer elemente flutuante anterior, empurrando ele para baixo quando clear está ativo

Contenção da figura: cria um novo modo de formatação que inclui os floats internos na altura do conteiner. Sem o flow-root o artigo pode encolher e diexar o SVG ultrapassar o limite inferior da caixa

Porque não desativa o float: pois ele apenas altera o posicionamento vertical do elemento no qual o foi atribuido, levando em consideração floats anteriores. Ele não é capaz de desativar a propriedade do atributo em si

## 11

Pois o position absolute junto ao argumento z-index 1 cria uma ideia de empilhamento, impossibilitando que mesmo com alteração de z-index eles troquem de lugar. O z-index auto não cria empilhamento, deixando o filho participar da comparação de valores de z-index. Já o z-index 0 cria um argumento de nivel 0, mantendo o filho preso abaixo de B

## 12

O website é possivel de se navegar usando Tab e possui textos legiveis

## Respostas Finais

## 1

Pois width trata apenas da area do conteudo, fazendo com que variaveis extras como padding e border ultrapassem o limite. Essas mesmas variaveis são inclusas como somas extras, adiiconando a area de fora do conteiner

## 2

Altura permite achatar a altura do conteudo, ou estica-la, enquanto o overflow pode omitir ou adicionar uma rolagem em conteiners que ultrapassam o limite de area. Em .avisos é possivel observar que overflow é mais eficiente.

## 3

static, relative e sticky mantem espaço, já absolute e fixed não. o comportamento de float é diferente pois por mais que ele saia do fluxo, continua a ser contornado por texto

## 4

independente do z-index, o contexto de empilhamento de A faz com que ele sempre fique encima

## 5

posicionament e float podem alterar o visual sem mudar o como o browser processa a pagina, desalinhando com o tab pode selecionar certos elementos
