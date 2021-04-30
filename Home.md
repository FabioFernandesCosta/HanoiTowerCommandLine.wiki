# O JOGO
## História e Lenda
A torre de Hanói, também conhecida por torre de bramanismo ou quebra-cabeças do
fim do mundo, foi inventada e vendida como brinquedo, no ano de 1883, pelo matemático
francês Edouard Lucas. Segundo ele, o jogo que era popular na China e no Japão veio do
Vietnã. O matemático foi inspirado por uma lenda Hindu, a qual falava de um templo em
Benares, cidade Santa da Índia, onde existia uma torre sagrada do bramanismo, cuja função
era melhorar a disciplina mental dos jovens monges. De acordo com a lenda, no grande
templo de Benares, debaixo da cúpula que marca o centro do mundo, há uma placa de bronze
sobre a qual estão fixadas três hastes de diamante. Em uma dessas hastes, o deus Brama, no
momento da criação do mundo, colocou 64 discos de ouro puro, de forma que o disco maior
ficasse sobre a placa de bronze e os outros decrescendo até chegar ao topo. A atribuição que
os monges receberam foi de transferir a torre formada pelos discos, de uma haste para outra,
usando a terceira como auxiliar com as restrições de movimentar um disco por vez e de nunca
colocar um disco maior sobre um menor. Os monges deveriam trabalhar com eficiência noite
e dia e, quando terminassem o trabalho, o templo seria transformado em pó e o mundo
acabaria.

Fonte = https://www.ibilce.unesp.br/Home/Departamentos/Matematica/labmat/torre_de_hanoi.pdf

## REGRAS

- Um disco de valor maior jamais pode ficar por cima de uma disco de valor menor
- Só é possível mover um disco por jogada
- Só é possível mover um disco que está no topo da torre, ou seja, quando não existe nenhum disco por cima deste que se deseja mover

## OBJETIVO

- Mover todos os discos da primeira pilha para a terceira pilha, seguindo as regras do jogo

# AGENTES

## BFS

## DFS

O agente DFS recebe o estado inicial do jogo e partir dele gera os espaços de estado possíveis, ou seja, os que cumprem as regras do jogo, e armazena na pilha de decisões, sempre amarrando o espaço no inicio da fila afim de percorrer todo um caminho antes de eliminar e seguir para outro caminho irmão. Como o jogo conta com movimentos que desafazem a refazem um mesmo estado, ou seja, ao executar um movimento, nada impede de voltar ao estado anterior com um movimento contrário, o BFS armazena uma pilha de espaço de estados já gerados que residem na pilha de decisão, e em tese não saem e não podem sair dessa pois os espaços de estado gerados são todos válidos e um determinado espaço de estado não pode ser considerado proibido uma vez que ele pode ser um espaço intermediário até a vitória, para isso o caminho da vitória armazena os caminhos já passados, e aqui sim acontece o retrocesso, pois um determinado caminho passado pode não ser relevante para a vitória. É importante frisar que o DFS não costuma achar o melhor caminho, por isso a lista dos espaços de estados já visitados até a vitória conterá muitos caminhos "irrelevantes" mas que foram visitados até a vitória, e por isso estão incluídos na mesma.

