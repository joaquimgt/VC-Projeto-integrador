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

- **Mecânica:** responsável pela estrutura física do carrinho, incluindo o chassi, a fixação dos motores, as rodas e a organização dos componentes. O projeto mecânico está sendo atualizado para melhorar a distribuição dos componentes e o desempenho do veículo.
- **Eletrônica:** composta pelo ESP32, pelo driver de motores e pelas conexões elétricas necessárias para controlar o motor CC. Também inclui a organização da alimentação e a integração dos componentes eletrônicos.
- **Software:** Responsável pelo desenvolvimento da programação do ESP32, sendo criados dois códigos independentes para o controle do carrinho: um utilizando Bluetooth, conectado e controlado pelo aplicativo BT CAR CONTROLLER, e outro utilizando Wi-Fi, permitindo a conexão direta entre o ESP32 e o celular, sem a necessidade de um roteador externo. Ambos os códigos permitem controlar a movimentação do carrinho, incluindo o sentido de rotação e a velocidade dos motores, além da integração com os demais componentes eletrônicos.
- **Comunicação:** prevê a comunicação com o sistema de controle da competição por UDP, conforme o protocolo definido pela organização. A câmera ESP32-S3-CAM também está prevista para transmitir imagens por Wi-Fi para um celular.
- **Alimentação:** tensão de 8,4 V, com corrente máxima aproximada de 2 A.

---

## 4. Estado atual do desenvolvimento
*- 0.0-Criação do repositório no github*;  
*- 0.1-Criação da planilha de planejamento*;    
*- 0.2-Inicio do desenvolvimento dos sistemas*;    
*- 0.3-Desenvolvimento do novo chassi e organização dos componentes no hardware*.;    
*- 0.4-Projeto do carrinho no Fusion360*.;  
*- 0.5-Controle do carrinho com a fonte de bancada*.;   
*- 0.6-Desenvolvimento do código para comandos via Bluetooth*.;   
*- 0.7-Sistema de direção básica testado*.;  
*- 0.8-Teste de desenvolvimento com rodas frontais*.;   
*- 0.9-Organização do carrinho e documentos para avaliação da Etapa 1*.;  
*- 1.0-Criação de um novo carrinho*.;  
*- 1.1-Chassi pronto, e sistema elétrico também*.;  
*- 1.2-Testes com código via bluethooth*.;  
*- 1.3-Primeiros testes com o volante*.;  
*- 1.4-Treinamento do piloto(carro pronto)*.;  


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

Registrar os testes relevantes do projeto. Para registros mais detalhados, utilizar `docs/testes/`.

| Data | Teste | Resultado | Próxima ação |
|---|---|---|---|
| 18/9/2026 | Funcionamento das rodas do carrinho | Funcionaram corretamente | Criar código de controle |
| 18/9/2026 | Montagem do chassi oferecido pelo professor | Carro estável porém pesado | Organizar componentes no carro |
| 25/9/2026 | Controle do carrinho | Código funcionou muito bem, carrinho com movimentação livre | Avançar no código visando eficiência |
| 25/9/2026 | Roda ball carter no carrinho | Ideia interessante mas gerou bastante atrito e redução de velocidade | Conseguir rodas para a frente do carro |
| 10/10/2026 | Carro novo , mecânica inicial (rotação, direção etc) |
| 16/10/2026 | dirigibilidade pelo bluethooth |
| 19/11/2026 | Testes no volante |

---

## 10. Observações

O projeto sofreu várias alterações durante seu tempo de duração, mas no final o resultado foi bastante satisfatório embora totalmente diferente de algumas ideias iniciais. As quais foram pensadas, descartadas e/ou aprimoradas no modelo final.
