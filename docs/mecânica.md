## Desenvolvimento do sistema mecânico do projeto ##

*Estrutura mecânica inicial:*

<img width="1200" height="896" alt="image" src="https://github.com/user-attachments/assets/51c70b72-56cd-4c54-b855-56e5d7b300b0" />

*Objetivo:*
- Desenvolver a estrutura mecânica do carrinho;
- Integrar o sistema de tração e a roda boba;
- Fixar a ESP32-CAM e o servo motor ao chassi;
- Garantir estabilidade e organização dos componentes.

*Estrutura:*

O chassi será composto por uma estrutura de plastico (feito na 3D), responsável pela sustentação dos componentes e pela distribuição da massa do carrinho.

As duas rodas motrizes são posicionadas nas laterais do chassi e conectadas aos motores CC com caixa de redução. Na região frontal é instalada uma roda boba, responsável pelo apoio da extremidade do carrinho e pela redução do atrito durante as mudanças de direção.

A parte superior do chassi será utilizada para a fixação dos componentes eletrônicos, incluindo o ESP32, a ponte H e a alimentação do sistema.

Na região frontal, será instalado um suporte para a ESP32-CAM. O suporte será conectado ao microservo SG90, possibilitando o movimento angular da câmera.

Na parte traseira será instalado um aerofólio, utilizado como elemento complementar à estrutura e à estética do protótipo.

*Componentes mecânicos:*
Componente	Tipo/Especificações
Chassi	Estrutura de placas para suporte dos componentes
2x Rodas motrizes	Rodas acopladas aos motores CC
Roda boba	Roda livre para apoio e estabilidade
2x Motores	Motor CC com caixa de redução
Suporte da ESP32-CAM	Estrutura de fixação e movimentação da câmera
Servo motor	MicroServo SG90
Aerofólio	Elemento estrutural e estético traseiro
Elementos de fixação	Parafusos, porcas e espaçadores

*Distribuição dos componentes:*

A distribuição dos componentes foi definida de maneira a aproveitar o espaço disponível no chassi e manter uma disposição organizada.

Parte frontal: ESP32-CAM e servo motor;
- Laterais: duas rodas motrizes e seus respectivos motores;
- Parte central: ESP32 e componentes de controle;
- Parte superior/traseira: ponte H e alimentação;
- Parte inferior/frontal: roda boba;
- Parte traseira: aerofólio.
*Observação:*

O conceito apresentado inicialmente possuía uma turbina/motor adicional na parte traseira. Após a análise do projeto, a utilização da turbina foi descartada, permanecendo no sistema apenas os componentes necessários para a locomoção, controle e transmissão de vídeo.
<img width="784" height="498" alt="image" src="https://github.com/user-attachments/assets/22fa0375-950d-4d91-a0eb-bf3ccd06f7f5" />

<img width="801" height="500" alt="image" src="https://github.com/user-attachments/assets/9a550000-15b8-4012-80db-c8d91160d67e" />

Decidimos fazer um troca da roda boba pela ball caster roda omnidirecional, pra ter uma maior estabilidade nas curvas, porém o material utilizado (PLA) não teve um bom deslizamento no chão fazendo o carro perder velocidade.

*imagem unicamente ilustrativa da roda que usamos:*

<img width="510" height="456" alt="image" src="https://github.com/user-attachments/assets/a64bd4c4-6887-4d00-b65f-495134cb3830" />

Porem após a reunião com o professor soares dia 09/10 optamos por trocar o uso da roda omnidirecional por um sistema 4WD para garantir mais estabilidade no nosso percurso e pra garantir que o carro faça curvas sem perder tanta velocidade.




**Objetivos iniciais:**
- Desenvolver a estrutura mecânica do carrinho;
- Integrar o sistema de tração e apoio;
- Desenvolver um suporte para posicionamento da câmera;
- Garantir estabilidade e organização dos componentes;
- Proporcionar espaço adequado para a acomodação dos componentes eletrônicos e da alimentação.

##  Desenvolvimento e evolução do chassi

Inicialmente, foi considerada a utilização de uma estrutura em acrílico para a fabricação do chassi. Entretanto, após avaliações do projeto, essa opção foi descartada devido ao peso da estrutura, que poderia comprometer a mobilidade e o desempenho do protótipo.

Em substituição, foi adotado um modelo de **chassi automotivo com tração 4WD e compartimento interno para baterias (Battery Compartment Chassis)**, fabricado por impressão 3D utilizando PLA (ácido polilático).

A nova estrutura apresenta um compartimento central integrado, destinado à acomodação das baterias, permitindo melhor aproveitamento do espaço interno, organização dos componentes e distribuição da massa do carrinho.

Além disso, a fabricação por impressão 3D possibilitou a utilização de uma geometria personalizada, adequada às dimensões e necessidades do projeto.


##  Adaptação das rodas com anéis de borracha (O-rings)

Durante os testes do protótipo, foram adicionados anéis de borracha do tipo O-ring ao redor das rodas.

Essa adaptação foi realizada com o objetivo de aumentar o atrito entre as rodas e a superfície de contato, melhorando a aderência e a transmissão de força ao solo.

Os O-rings funcionam como elementos de revestimento, proporcionando maior resistência ao deslizamento e contribuindo para o desempenho do sistema de tração, especialmente durante as mudanças de direção.

##  Sistema de captura e transmissão de vídeo

Inicialmente, o projeto previa a utilização de uma ESP32-CAM para realizar a captura e transmissão das imagens durante o funcionamento do carrinho.

Entretanto, durante os testes, foram identificadas limitações relacionadas à qualidade das imagens e ao atraso na transmissão do vídeo (*delay*), comprometendo a visualização em tempo real e a eficiência do sistema.

Diante dessas dificuldades, optou-se por substituir a ESP32-CAM pela câmera de um smartphone, buscando obter melhor qualidade de imagem e reduzir os problemas de atraso na transmissão.

Para possibilitar a utilização do celular no protótipo, foi desenvolvido um suporte específico, também fabricado por impressão 3D em PLA. A estrutura foi projetada para acomodar e manter o smartphone fixado ao carrinho, permitindo o posicionamento adequado da câmera durante a operação.

## Componentes mecânicos

| Componente | Tipo/Especificações |
|---|---|
| Chassi | Estrutura automotiva com tração 4WD, fabricada em PLA |
| Compartimento de baterias | Compartimento interno integrado ao chassi |
| Rodas | Quatro rodas para o sistema de tração 4WD |
| Revestimento das rodas | Anéis de borracha (O-rings) |
| Motores | Motores CC responsáveis pela tração |
| Suporte para smartphone | Estrutura personalizada fabricada por impressão 3D |
| Aerofólio | Elemento estrutural e estético traseiro |
| Elementos de fixação | Parafusos, porcas e espaçadores |

##  Distribuição dos componentes

A distribuição dos componentes foi definida considerando o espaço disponível no chassi, a organização interna e o equilíbrio mecânico do protótipo.

- **Parte frontal:** suporte para smartphone e posicionamento da câmera;
- **Laterais:** rodas e respectivos elementos do sistema de tração;
- **Parte central:** compartimento interno destinado às baterias;
- **Parte superior:** acomodação e fixação dos componentes eletrônicos de controle;
- **Parte inferior:** estrutura de sustentação e conjunto de rodas;
- **Parte traseira:** aerofólio e elementos complementares da estrutura.

##  Registro visual do desenvolvimento

As imagens a seguir documentam a evolução do protótipo mecânico, destacando o chassi fabricado em PLA, o compartimento interno para as baterias, a configuração de quatro rodas e a utilização dos O-rings para melhorar a aderência ao solo.
<img width="1599" height="899" alt="WhatsApp Image 2026-12-18 at 02 15 33" src="https://github.com/user-attachments/assets/ea0f7344-fe2f-459d-9a9b-51ebfbd98bbb" />
<img width="899" height="1599" alt="WhatsApp Image 2026-12-18 at 02 15 32" src="https://github.com/user-attachments/assets/a5f8dd32-dfd0-44da-ae76-537f19d1ad78" />

## Considerações sobre as modificações

As alterações realizadas ao longo do desenvolvimento mecânico tiveram como principal finalidade melhorar a mobilidade, a estabilidade, a organização estrutural e o funcionamento geral do carrinho.

A substituição do acrílico pelo PLA, a adoção de um chassi com compartimento interno para as baterias, a implementação da tração 4WD e a utilização de O-rings representam adaptações realizadas a partir das necessidades identificadas durante a montagem e os testes do protótipo.

Além disso, a substituição da ESP32-CAM pela câmera de um smartphone, acompanhada do desenvolvimento de um suporte próprio por impressão 3D, representou uma melhoria na solução de captura de vídeo do projeto.

Dessa forma, a estrutura mecânica passou por um processo de aprimoramento contínuo, buscando atender às exigências de funcionamento e desempenho estabelecidas para o projeto.


