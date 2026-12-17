# Desenvolvimento dos sistemas eletrônicos do projeto #
## * Diagrama elétrico inicial: ##
<img width="914" height="558" alt="diagrama eletrico inicial" src="https://github.com/user-attachments/assets/dd4115d7-a620-4931-8a62-371e2ea3f755" />

### Objetivo: ###

- Esp32 cam destinado à transmissão do vídeo;
- Esp32 destinado ao controle dos motores;

### Observação: ###
Idealmente seria interessante utilizar somente o esp cam para as duas funções, mas algumas pesquisas indicaram que talvez haja 
interferência e perda de pacotes durante a transmissão do vídeo e do controle remoto.

### Alimentação: ###

- Inicialmente o uso de 4 pilhas AA, porém, em análise.


## Componentes: ##
| Componente | Tipo/Especificações |
|---|---|
| Esp32 Cam | Esp32 S3 cam |
| Esp32 | Esp32 devkitv1 |
| Ponte H | Módulo L298n |
|  Servo motor | MicroServo SG90 |
| 2x Motores cc | Motor cc com caixa de redução |
| R1 |  |
| R2 |  |
| C1 |  |
| Q1 |  |
| Motor Turbo | Motor cc |

# Reajuste técnico do sistema: #
A ideia do motor turbo não pareceu funcionar bem em testes, logo o carrinho foi montado utilizando um Esp32, ponte H e as baterias com um interruptor para ligar e desligar.

# Reajuste técnico do sistema: #
Novo carro, mudança na alimentação, ponte H, camera e sistema do motor.

## Componentes: ##
| Componente | Tipo/Especificações |
|---|---|
| Esp32 | Esp32 devkitv1 |
| Ponte H | ci L293D |
|  Servo motor | MicroServo SG90 |
| 1x Motor cc | Motor cc (acoplado a uma engrenagem) |
| CAPACITORES | 2x 100nF; 1x 460uF |
| Baterias | 2x 4.2V recarregáveis |
| Regulador de tensão | mini360 |

### Princípio de funcionamento: ###
A tensão das baterias que estão em série(8.4) é regulada para 5v. Após isso o esp e a ponte h são alimentados por essa tensão e o os comandos enviados pelo esp chegam no ci que aciona o motor e no servo que direciona o eixo frontal. Os capacitores servem pra suavizar as comutações rápidas na mudança de direção, além de segurar quedas momentâneas de tensão.

## Circuito pronto: ##
<img width="481" height="641" alt="image" src="https://github.com/user-attachments/assets/12a94e85-f209-4f93-9eec-503ec48182e5" />

<img width="481" height="641" alt="image" src="https://github.com/user-attachments/assets/c3695125-915b-483e-80a4-0291b9c365b4" />




  

