Neste repositorio se realiza a seleção do indice do beam usando uma rede Neural WiSARD, a inferencia é realizada a través de informações externas como posição dos veículos e dados obtidos por sensores LiDAR

São realizados diferentes pre-processamentos na busca da melhor acuracia que possa ser alcançada.

# PRE-PROCESSAMENTO DAS COORDENAS

As coordenadas de cada veículo foram "transformadas" em metros, com o intuito de criar uma grid chamada matriz Qs, esta matriz possui um tamanho de 23X250 e a posição de cada vehículo esta representada por '1' dentro de dita matriz.

![Screen Shot 2023-03-16 at 08 18 16](https://user-images.githubusercontent.com/65310634/225601187-fefce31d-0fac-4821-af36-07513cb41ae5.png)

A área de estudo = 337 X 202 m2
Sub-area de Estado = 23 X 250 m2 

a Transformação linear realizada foi a seguinte 


x_min, y_min = valor da coordenada mínima dentre o banco de dados
x_max, y_max = valor da coordenada máxima dentre o banco de dados

x_diff = x_max - x_min              y_diff = y_max - y_min

posicao_x_veiculo_mtrs = (posicao_veiculo_em_x_coord - x_diff)/x_max_coord
posicao_y_veiculo_mtrs = (posicao_veiculo_em_y_coord - x_diff)/y_max_coord

