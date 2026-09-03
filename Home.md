# Sharkboy e Lavagirl: Jogo em 3D na Unity
O projeto a ser apresentado é um trabalho escolar com objetivo de criar um jogo adaptado do filme "As Aventuras de Sharkboy e Lavagirl em 3D", onde escolhemos duas cenas do filme para adaptar em experiencias jogáveis na Unity com C#. 

Nosso jogo vai ter:
* 1 tela inicial de menu
* 2 cenas jogáveis
* 1 tela de crédito

As cenas escolhidas foram:

## Cena 1: Luta contra as Extensões e Senhor Elétrico
<img width="900" height="453" alt="image" src="https://github.com/user-attachments/assets/a7df4229-1170-42a0-9d30-569e888bbfb1" />

Nesta cena, o jogador (Sharkboy) tem que passar um corredor derrotando as Extensões inimigas, e chegar no Senhor Elétrico para ser inevitavelmente derrotado. As extensões usam a função de **Raycast** para detectar uma área em que botem bater no chão tentando acertar o jogador, e se errar, fica preso no chão para o jogador conseguir o atacar. Terão no total 6 Extensões esperando no corredor, e assim que o protagonista chegar no Senhor Elétrico, assim como no filme, ele será derrotado e jogado para a próxima fase independente das suas ações.

Conceitos aplicados:
* Interação via teclado e/ou mouse
* Colisões
* Raycast
* Iluminação
* Orientação á objetos

## Cena 2: Caminho até o cemitério dos Sonhos
<img width="974" height="530" alt="image" src="https://github.com/user-attachments/assets/3b0df9c2-8bfc-4f41-a0b4-e60e78935e36" />

Depois de ser jogado na vala do covil do Senhor Elétrico, ele cai na plataforma do caminho que começa a se mover assim que ele chega. Vários relógios cucos aparecem ao longo do caminho, tentando acertar o jogador. Sempre que vão atacar, aparece um aviso na tela para abaixar ou pular, e se o jogador for atingido, ele toma dano. Ao chegar no mínimo de vida e sofrer outro acerto, o jogador é empurrado e cai da plataforma, reiniciando a fase. Depois de percorrer todo o caminho, o jogador cai no cemitério dos sonhos e "a demo" do jogo acaba, levando para a tela de créditos.

Conceitos aplicados:
* Interação via teclado e/ou mouse
* Colisões
* Físicas
* Iluminação
* Junções
* Orientação a objetos

## Esboço das cenas
### Cena 1
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/404395f2-e116-4345-a70d-241409885af7" />

### Cena 2
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/077f27cf-cd01-46ac-a76a-c3652172ad33" />

## Conclusão
Assim acaba o jogo. O projeto não precisa contar a história do filme todo, apenas uma parte do enredo, e escolhemos essas duas cenas para fazer isso, justamente por serem cenas muito convenientes para fazer uma parte jogável e interagível.