# Projeto Integrador — Competição de Carrinhos

## Velozes e curiosos (VC)

**Nome da equipe:** Equipe Velozes e curiosos(VC)  
**Turma:** MECA 3M  
**Professor técnico:** José Soares Batista Lopes

### Integrantes e áreas de atuação

| Integrante | Área principal | Responsabilidades |
|---|---|---|
| Lucas Podosk | Piloto e calibração | Testes de dirigibilidade, calibração e operação |
| Maria Eduarda | Mecânica | Chassi, direção, transmissão e montagem |
| Ana Allyce e Maria Eloisa | Projeto e documentação | Arquitetura, desenhos, organização da documentação |
| Joaquim | Eletrônica e integração elétrica | Alimentação, drivers, motores, sensores e conexões |
| Lucas Gabriel | Software e controle | Comunicação, controle, sensores e automação |

---

## 1. Objetivo do projeto

Desenvolver um veículo terrestre em pequena escala para participação na Competição de Carrinhos do Projeto Integrador. O veículo deverá percorrer a pista definida pela organização, respeitando os requisitos do regulamento e utilizando a interface de controle disponibilizada.

---

## 2. Conceito da solução

Solução escolhida pela equipe.

- **Arquitetura de tração:** mini redução com motor cc;
- **Direção:** Eixo direcional;
- **Controlador principal:** ESP32 devkitv1;
- **Driver de motores:** Ponte H (L293d);
- **Câmera embarcada:** Câmera de um celular;
- **Estratégia de alimentação:** 2 baterias AA recarregáveis;
- **Recursos de automação:** imagem do celular transmitida pro computador via WiFi.

---

## 3. Arquitetura geral

Exemplo de organização:

```text
Volante da organização
        |
        | UDP
        v
      ESP32
        |
        +--> controle do motore
        +--> Servo
        |
        +--> MQTT --> telemetria

Celular embarcado --> transmissão de vídeo
```

### Subsistemas

- **Mecânica:** responsável pela estrutura física do carrinho, abrangendo o chassi, a fixação dos motores, as rodas e a disposição dos componentes. O projeto mecânico está passando por atualizações com o objetivo de otimizar a distribuição dos elementos, melhorar a organização estrutural e aprimorar o desempenho do veículo.

- **Eletrônica:** composta pelo microcontrolador ESP32, pelo driver de motores e pelas conexões elétricas necessárias ao acionamento dos motores de corrente contínua (CC). Também contempla a organização do sistema de alimentação e a integração entre os componentes eletrônicos, garantindo o funcionamento adequado do conjunto.

- **Software:** responsável pelo desenvolvimento e pela implementação dos códigos de programação do ESP32. Estão sendo desenvolvidas duas versões independentes para o controle do carrinho: uma baseada em Bluetooth, utilizando o aplicativo BT CAR CONTROLLER, e outra baseada em Wi-Fi, que permite a conexão direta entre o ESP32 e o celular, sem a necessidade de um roteador externo. Ambas as versões possibilitam o controle da movimentação do veículo, incluindo a definição do sentido de rotação e da velocidade dos motores, além da integração com os demais componentes eletrônicos.

- **Comunicação:** prevê a comunicação com o sistema de controle da competição por meio do protocolo UDP, seguindo as especificações estabelecidas pela organização. Além disso, a câmera ESP32-S3-CAM deverá transmitir imagens via Wi-Fi para um celular, permitindo o monitoramento visual do veículo.

- **Alimentação:** sistema projetado para operar com tensão de 8,4 V e fornecer corrente máxima aproximada de 2 A, atendendo aos requisitos energéticos dos componentes do carrinho.
---

## 4. Estado atual do desenvolvimento

- **0.0** – Criação do repositório no GitHub;
- **0.1** – Criação da planilha de planejamento;
- **0.2** – Início do desenvolvimento dos sistemas;
- **0.3** – Desenvolvimento do novo chassi e organização dos componentes de hardware;
- **0.4** – Modelagem do carrinho no Fusion 360;
- **0.5** – Testes de controle do carrinho utilizando a fonte de bancada;
- **0.6** – Desenvolvimento do código para controle via Bluetooth;
- **0.7** – Desenvolvimento e teste do sistema básico de direção;
- **0.8** – Testes de desenvolvimento com rodas dianteiras;
- **0.9** – Organização do carrinho e dos documentos para a avaliação da Etapa 1;
- **1.0** – Construção de um novo carrinho;
- **1.1** – Conclusão da montagem do chassi e do sistema elétrico;
- **1.2** – Realização de testes com o código de controle via Bluetooth;
- **1.3** – Realização dos primeiros testes com o volante;
- **1.4** – Início do treinamento do piloto, com o carrinho finalizado.

### Concluído

- [✓] Definição da arquitetura geral
- [✓] Projeto mecânico inicial
- [✓] Diagrama elétrico inicial
- [✓] Comunicação com o sistema da organização
- [✓] Controle dos motores em bancada
- [✓] Integração mecânica
- [✓] Integração eletroeletrônica
- [✓] Teste do veículo em movimento
- [✓] Integração da câmera


---

## 5. Planejamento

O planejamento semanal da equipe está disponível em:

[`PLANEJAMENTO.md`](PLANEJAMENTO.md)

O registro semanal de atividades está disponível em:

[`PROGRESSO.md`](PROGRESSO.md)

---

## 6. Documentação técnica

Documentação técnica nas seguintes pastas:

- Arquitetura geral: **docs -> arquitetura_e_design.md**
- Projeto mecânico: **docs -> mecânica.md**
- Diagrama elétrico: **docs -> Eletrônica.md**
- Documentação do software: **docs -> Software.md**
- Lista de materiais: **docs -> mecânica.md**
- Registros de testes: **README.md**


---

## 7. Materiais e componentes

| Item | Quantidade | Origem | Situação |
|---|---:|---|---|
| ESP32 | 1 | Kit da organização | Disponível |
| Motor DC | 1 | pessoal | Disponível |
| Driver de motor | 1 | pessoal | Disponível |
| Servo motor | 1 | pessoal | Disponível |

---

## 8. Comunicação com a organização

### Comandos

- Protocolo: Mqtt
- Porta: 1880


Formato esperado:

```json
{
  "sequencia": 123,
  "volante": 0,
  "aceleracao": 0,
  "habilitado": true
}
```

### Telemetria

- Protocolo: MQTT 
- Porta: 1880
- Tópico previsto: `dados_volante`



---

## 9. Testes realizados

Registrar os testes relevantes realizados durante o desenvolvimento do projeto. Para registros mais detalhados, utilizar `docs/testes/`.

| Data | Teste | Resultado | Próxima ação |
|---|---|---|---|
| 18/9/2026 | Funcionamento das rodas do carrinho | As rodas funcionaram corretamente. | Desenvolver o código de controle do carrinho. |
| 18/9/2026 | Montagem do chassi oferecido pelo professor | O carrinho apresentou estabilidade, porém demonstrou excesso de peso. | Organizar e otimizar a disposição dos componentes no veículo. |
| 25/9/2026 | Controle do carrinho | O código funcionou corretamente, permitindo a movimentação livre do veículo. | Aprimorar o código, visando maior eficiência no controle. |
| 25/9/2026 | Teste da roda ball caster no carrinho | A utilização da roda apresentou resultados interessantes, porém gerou atrito excessivo e redução da velocidade do veículo. | Adquirir rodas adequadas para a parte dianteira do carrinho. |
| 10/10/2026 | Testes iniciais da mecânica do novo carrinho | Foram realizados testes iniciais de rotação e direção, avaliando o funcionamento da nova estrutura. | Ajustar a mecânica e aprimorar a dirigibilidade do veículo. |
| 16/10/2026 | Teste de dirigibilidade via Bluetooth | Foi avaliado o controle da movimentação do carrinho por meio da conexão Bluetooth. | Aprimorar a resposta aos comandos e a estabilidade da comunicação. |
| 19/11/2026 | Testes com o volante | Os testes apresentaram resultados satisfatórios, com funcionamento adequado e boa resposta aos comandos. | Realizar ajustes finos, caso necessário, e avançar para os próximos testes do sistema. |

---

## 10. Observações

Ao longo do desenvolvimento, o projeto passou por diversas alterações e adaptações. Apesar de o resultado final apresentar diferenças significativas em relação a algumas das ideias inicialmente propostas, o resultado alcançado foi bastante satisfatório. Durante o processo, diferentes soluções foram avaliadas, sendo algumas descartadas e outras aprimoradas até chegar à configuração final do carrinho. Essas mudanças contribuíram para o aperfeiçoamento do projeto, permitindo superar desafios e encontrar soluções mais adequadas às necessidades do veículo.
