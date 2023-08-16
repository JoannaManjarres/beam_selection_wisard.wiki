Neste repositorio se realiza a seleção do indice do beam usando uma rede Neural WiSARD, a inferencia é realizada a través de informações externas como posição dos veículos e dados obtidos por sensores LiDAR

# ANÁLISE DOS DADOS

<img width="562" alt="Screenshot 2023-08-15 at 11 35 51" src="https://github.com/JoannaManjarres/beam_selection_wisard/assets/65310634/a6d12516-a193-4b51-bebe-7bc9966e2390">



<img width="250" alt="Screenshot 2023-08-16 at 10 39 25" src="https://github.com/JoannaManjarres/beam_selection_wisard/assets/65310634/5d164818-de0b-49ec-8305-871f1a3c085b">

<img width="250" alt="Screenshot 2023-08-16 at 10 39 44" src="https://github.com/JoannaManjarres/beam_selection_wisard/assets/65310634/02bf39b8-fdbb-4a0e-9176-97396eb6cb2c">

São realizados diferentes pre-processamentos na busca da melhor acuracia que possa ser alcançada.

# PRE-PROCESSAMENTO DAS COORDENAS

As coordenadas de cada veículo foram "transformadas" em metros, com o intuito de criar uma grid chamada matriz Qs, esta matriz possui um tamanho de 23X250 e a posição de cada vehículo esta representada por '1' dentro de dita matriz.

![Screen Shot 2023-03-16 at 08 18 16](https://user-images.githubusercontent.com/65310634/225601187-fefce31d-0fac-4821-af36-07513cb41ae5.png)
![Screen Shot 2023-03-16 at 08 34 26](https://user-images.githubusercontent.com/65310634/225604774-9b232d38-17e8-48de-93cb-5c8159245be9.png)

A área de estudo = 337 X 202 m2
Sub-area de estudo = 23 X 250 m2 

Assim, cada episodio da base de dados, pussui uma matriz Qs com as posicoes de TODOS os veículos envolvidos, e junto a esta matriz é adicionada uma matriz do mesmo tamanho apenas com a posicao de veiculo com conexao ao TX.

![Screen Shot 2023-03-16 at 08 41 27](https://user-images.githubusercontent.com/65310634/225606291-836601dd-aa1d-4c25-9790-b8f1712053f8.png)



# PRE-PROCESSAMENTO DAS COORDENAS - MODIFICADO
Neste pre-processamento as coordenadas de cada veículo também foram "transformadas" em metros, a diferenca da primeira proposta as coordenadas no exio X foram segregadas em duas Linhas, (vide a figura a seguir) as coordenadas no exio Y, foram arredondadas a números inteiros, chegando num valor máximo de 120. seendo assim esta nova matriz Qs possui um tamanho de [2X120] e a posição de cada vehículo esta representada por '1' dentro de dita matriz.


![Screen Shot 2023-03-16 at 08 45 50](https://user-images.githubusercontent.com/65310634/225607306-091620e3-2d37-45d4-a72a-0f711ccfcc15.png)

# PRE-PROCESSAMENTO DOS BEAMS


