Neste repositorio se realiza a seleção do indice do beam usando uma rede Neural WiSARD usando informações externas como posição dos veículos e dados obtidos por sensores LiDAR

São realizados diferentes pre-processamentos na busca da melhor acuracia que possa ser alcançada.

PRE-PROCESSAMENTO DAS COORDENAS

As coordenadas de cada veículo foram "transformadas" em metros, com o intuito de criar uma grid chamada matriz Qs, esta matriz possui um tamnho de 23X250 e a posicao de cada vehículo esta representada por '1' dentro da matriz.

A área de estudo = 337 X 202 m2
Sub-area de Estado = 23 X 250 m2 
