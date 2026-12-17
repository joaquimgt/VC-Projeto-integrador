# Código Teste: 01 (Bluethooth) #

```
 #include "BluetoothSerial.h"
BluetoothSerial SerialBT;

const int IN1 = 23;
const int IN2 = 22;
const int IN3 = 19;
const int IN4 = 18;
int ENA = 21;
int ENB = 4;

char sentidoFB; 
char sentidoRL;   
int velocidadeFB = 0;
int velocidadeRL = 0;

// Limiar mínimo onde seu motor realmente começa a girar com força
const int PWM_MINIMO = 100; 

// Função que escala o PWM de 0..255 para PWM_MINIMO..255
int ajustarPwmMinimo(int valorBruto) {
  if (valorBruto <= 0) return 0;
  
  // Mapeia o valor recebido de (1 até 255) para a faixa (PWM_MINIMO até 255)
  return map(valorBruto, 1, 255, PWM_MINIMO, 255);
}

void stop() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); 
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);
  Serial.println("~~Carro parado~~");
}

void setup() {
  Serial.begin(115200);
  Serial.println("ESP OK!");
  SerialBT.begin("ESP32_Carrinho");

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  stop();
}

void loop() {
  if (SerialBT.available()) {
    String comando = SerialBT.readStringUntil('\n');
    comando.trim();

    if (comando.length() > 0) {
      int lidos = sscanf(comando.c_str(), "%c%d%c%d", &sentidoFB, &velocidadeFB, &sentidoRL, &velocidadeRL);

      if (lidos == 4) {
        
        // 1. Aplica a escala para vencer o atrito inicial
        int velLinearAjustada = ajustarPwmMinimo(velocidadeFB);

        // 2. Define o sentido dos motores (F / B)
        switch (sentidoFB) {
          case 'F':
            digitalWrite(IN1, LOW);
            digitalWrite(IN2, HIGH);
            digitalWrite(IN3, LOW);
            digitalWrite(IN4, HIGH);
            break;

          case 'B':
            digitalWrite(IN2, LOW);
            digitalWrite(IN1, HIGH);
            digitalWrite(IN4, LOW);
            digitalWrite(IN3, HIGH);
            break;

          default:
            stop();
            break;
        }

        // 3. Calcula a velocidade para cada roda
        int velEsquerda = velLinearAjustada;
        int velDireita  = velLinearAjustada;

        // 4. Aplica o diferencial de curva
        switch (sentidoRL) {
          case 'L':
            velDireita = velLinearAjustada - velocidadeRL;
            break;

          case 'R':
            velEsquerda = velLinearAjustada - velocidadeRL;
            break;

          default:
            break;
        }

        // 5. Garante que os valores fiquem dentro de limites seguros (0 a 255)
        velEsquerda = constrain(velEsquerda, 0, 255);
        velDireita  = constrain(velDireita, 0, 255);

        // Se após o diferencial o motor ainda estiver com valor baixo (mas maior que 0), 
        // mantemos o patamar mínimo para a roda externa/interna não travar
        if (velEsquerda > 0 && velEsquerda < PWM_MINIMO) velEsquerda = PWM_MINIMO;
        if (velDireita > 0 && velDireita < PWM_MINIMO) velDireita = PWM_MINIMO;

        // 6. Envia o sinal PWM ajustado para a Ponte H
        if (sentidoFB == 'F' || sentidoFB == 'B') {
          analogWrite(ENA, velEsquerda);
          analogWrite(ENB, velDireita);
        }
      }
    }
  }

  delay(10); 
}
```
# Código Teste: 02 (Wi-fi) #

```

#include <WiFi.h>
#include <WebServer.h>

// 1. GPIO
const int IN1 = 23;
const int IN2 = 22;
const int IN3 = 19;
const int IN4 = 18;
const int ENA = 21;
const int ENB = 4;

// 2. Rede Wi-Fi do carrinho
const char* ssid = "VelozeseCuriosos";
const char* password = "123321123";

WebServer server(80);

const int PWM_MINIMO = 100;
const int velocidade = 180;

char direcao = 'S';
char ultimaDirecao = 'S';

unsigned long tempoParada = 0;
bool esperando = false;

int ajustarPwm(int valor) {
  if (valor == 0) return 0;
  return map(valor, 1, 255, PWM_MINIMO, 255);
}

void pararMotores() {
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void mover(char comando) {
  int pwm = ajustarPwm(velocidade);

  switch (comando) {
    case 'F':
      digitalWrite(IN1, LOW);
      digitalWrite(IN2, HIGH);
      digitalWrite(IN3, LOW);
      digitalWrite(IN4, HIGH);
      break;

    case 'B':
      digitalWrite(IN1, HIGH);
      digitalWrite(IN2, LOW);
      digitalWrite(IN3, HIGH);
      digitalWrite(IN4, LOW);
      break;

    case 'L':
      digitalWrite(IN1, HIGH);
      digitalWrite(IN2, LOW);
      digitalWrite(IN3, LOW);
      digitalWrite(IN4, HIGH);
      break;

    case 'R':
      digitalWrite(IN1, LOW);
      digitalWrite(IN2, HIGH);
      digitalWrite(IN3, HIGH);
      digitalWrite(IN4, LOW);
      break;

    default:
      pararMotores();
      return;
  }

  analogWrite(ENA, pwm);
  analogWrite(ENB, pwm);
}

void receberComando(char comando) {
  if (comando == 'S') {
    direcao = 'S';
    ultimaDirecao = 'S';
    esperando = false;
    pararMotores();
    return;
  }

  if (comando != direcao) {
    pararMotores();

    direcao = comando;
    ultimaDirecao = 'S';

    tempoParada = millis();
    esperando = true;
  }
}

void frente() {
  receberComando('F');
  server.send(200, "text/plain", "Frente");
}

void tras() {
  receberComando('B');
  server.send(200, "text/plain", "Tras");
}

void esquerda() {
  receberComando('L');
  server.send(200, "text/plain", "Esquerda");
}

void direita() {
  receberComando('R');
  server.send(200, "text/plain", "Direita");
}

void parar() {
  receberComando('S');
  server.send(200, "text/plain", "Parado");
}

void handleRoot() {
  String html = R"rawliteral(
  <!DOCTYPE html>
  <html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle do Carrinho</title>

    <style>
      body {
        text-align: center;
        font-family: Arial;
        background: #eeeeee;
      }

      button {
        width: 100px;
        height: 65px;
        font-size: 18px;
        margin: 6px;
        touch-action: none;
      }
    </style>

    <script>
      function enviar(comando) {
        fetch('/' + comando);
      }

      function configurar(id, comando) {
        const botao = document.getElementById(id);

        botao.addEventListener('pointerdown', function(e) {
          e.preventDefault();
          botao.setPointerCapture(e.pointerId);
          enviar(comando);
        });

        botao.addEventListener('pointerup', function() {
          enviar('S');
        });

        botao.addEventListener('pointercancel', function() {
          enviar('S');
        });

        botao.addEventListener('lostpointercapture', function() {
          enviar('S');
        });
      }

      window.onload = function() {
        configurar('frente', 'F');
        configurar('tras', 'B');
        configurar('esquerda', 'L');
        configurar('direita', 'R');
      };
    </script>
  </head>

  <body>
    <h2>Carrinho ESP32</h2>

    <button id="frente">Frente</button><br>

    <button id="esquerda">Esquerda</button>
    <button id="direita">Direita</button><br>

    <button id="tras">Tras</button>
  </body>
  </html>
  )rawliteral";

  server.send(200, "text/html", html);
}

void setup() {
  Serial.begin(115200);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  pararMotores();

  WiFi.softAP(ssid, password);

  Serial.println("Wi-Fi do carrinho iniciado");
  Serial.print("IP: ");
  Serial.println(WiFi.softAPIP());

  server.on("/", handleRoot);
  server.on("/F", frente);
  server.on("/B", tras);
  server.on("/L", esquerda);
  server.on("/R", direita);
  server.on("/S", parar);

  server.begin();
}

void loop() {
  server.handleClient();

  if (esperando && millis() - tempoParada >= 80) {
    esperando = false;
    ultimaDirecao = direcao;
    mover(direcao);
  }
}

```
# Código Bluethooth (finalizado) #

```
#include "BluetoothSerial.h"
#include <ESP32Servo.h>
BluetoothSerial SerialBT;
Servo meuServo;

const int IN1 = 27;//27
const int IN2 = 26;//26
const int EN = 13;//13


char sentidoFB = 'S'; 
char sentidoRL = 'S';   
int velocidadeFB = 0;
int grausRL = 0;

const int PWM_MINIMO = 100; 

int ajustarPwmMinimo(int valorBruto) {
  if (valorBruto <= 0) return 0;
  return map(valorBruto, 1, 255, PWM_MINIMO, 255);
}

void stop() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  analogWrite(EN, 0);
}

void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32_Carrinho");
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(EN, OUTPUT);
  meuServo.attach(25, 500, 2400);
  meuServo.write(54);
  stop();
}

void loop() {
  
  // LEITURA BLUETOOTH ANTI-GLITCH (Foco 100% no controle do carrinho)
  String ultimoComando = "";
  while (SerialBT.available()) {
    String temp = SerialBT.readStringUntil('\n');
    temp.trim();
    if (temp.length() > 0) {
      ultimoComando = temp; 
    }
  }

  if (ultimoComando.length() > 0) {
    int lidos = sscanf(ultimoComando.c_str(), "%c%d%c%d", &sentidoFB, &velocidadeFB, &sentidoRL, &grausRL);

    if (lidos == 4) {
      int velLinearAjustada = ajustarPwmMinimo(velocidadeFB);

      // Controle dos Motores (F / B)
      switch (sentidoFB) {
        case 'F':
          digitalWrite(IN1, LOW);
          digitalWrite(IN2, HIGH);
          analogWrite(EN, velLinearAjustada);
          break;
        case 'B':
          digitalWrite(IN2, LOW);
          digitalWrite(IN1, HIGH);
          analogWrite(EN, velLinearAjustada);
          break;
        default:
          stop();
          break;
      }

      // Controle do Servo (L / R)
      switch (sentidoRL) {
        case 'L':
          meuServo.write(map(grausRL, 0, 255, 54, 97));
          break;
        case 'R':
          meuServo.write(map(grausRL, 0, 255, 54, 10));
          break;
        default:
          break;
      }
    }
  }
}
```
# Código WIFI (teste) #

```
#include <WiFi.h>
#include <PubSubClient.h>
#include <ESP32Servo.h>
#include <math.h>

// Configurações Wi-Fi e MQTT
const char* WIFI_SSID   = "LITEC";
const char* WIFI_PASS   = "liteclitec";
const char* MQTT_SERVER = "192.168.168.101";
const int   MQTT_PORT   = 1883;
const char* MQTT_TOPIC  = "dados_volante";

WiFiClient espClient;
PubSubClient mqttClient(espClient);
Servo meuServo;

// Pinos da Ponte H e Servo
const int IN1 = 27;
const int IN2 = 26;
const int EN  = 13;
const int SERVO_PIN = 25;

// Calibração do Servo e PWM
const int ANGULO_CENTRO = 54;
const int ANGULO_ESQ    = 97; // Valor do volante = -1.0
const int ANGULO_DIR    = 10; // Valor do volante = +1.0
const int PWM_MINIMO    = 100;
const float ZONA_MORTA  = 0.05f; // Evita ruído próximo de 0

int ajustarPwmMinimo(int valorBruto) {
  if (valorBruto <= 0) return 0;
  return map(valorBruto, 1, 255, PWM_MINIMO, 255);
}

void stopMotor() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  analogWrite(EN, 0);
}

// Converte eixo de -1.0 (esquerda) a +1.0 (direita) para ângulo do servo
int calcularAnguloServo(float direcao) {
  direcao = constrain(direcao, -1.0f, 1.0f);
  if (fabs(direcao) < ZONA_MORTA) {
    return ANGULO_CENTRO;
  }

  if (direcao < 0.0f) {
    // -1.0 -> ANGULO_ESQ (97), 0.0 -> ANGULO_CENTRO (54)
    float fator = (-direcao); // 0.0 a 1.0
    return (int)round(ANGULO_CENTRO + fator * (ANGULO_ESQ - ANGULO_CENTRO));
  } else {
    // 0.0 -> ANGULO_CENTRO (54), +1.0 -> ANGULO_DIR (10)
    float fator = direcao; // 0.0 a 1.0
    return (int)round(ANGULO_CENTRO + fator * (ANGULO_DIR - ANGULO_CENTRO));
  }
}

// Aplica acelerador: > 0 frente (0..1), < 0 ré (0..-1), 0 parado
void aplicarAcelerador(float acelerador) {
  acelerador = constrain(acelerador, -1.0f, 1.0f);

  if (fabs(acelerador) < ZONA_MORTA) {
    stopMotor();
    return;
  }

  int valorBruto = (int)round(fabs(acelerador) * 255.0f);
  int pwm = ajustarPwmMinimo(valorBruto);

  if (acelerador > 0.0f) {
    // Frente
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    analogWrite(EN, pwm);
  } else {
    // Ré
    digitalWrite(IN2, LOW);
    digitalWrite(IN1, HIGH);
    analogWrite(EN, pwm);
  }
}

// Aceita formatos como: "-0.45,0.80" ou "-0.45 0.80" ou "dir:-0.45,acel:0.80"
void interpretarPayload(const String& msg) {
  float dirVal = 0.0f;
  float acelVal = 0.0f;
  bool achouDir = false;
  bool achouAcel = false;

  // Tenta extrair dois números separados por vírgula, espaço, ponto e vírgula ou barra
  String limpa = msg;
  limpa.replace("dir:", "");
  limpa.replace("acel:", "");
  limpa.replace("{", "");
  limpa.replace("}", "");
  limpa.replace("\"", "");
  limpa.trim();

  char buf[80];
  limpa.toCharArray(buf, sizeof(buf));

  char* token = strtok(buf, ",; ");
  while (token != nullptr) {
    float num = atof(token);
    if (!achouDir) {
      dirVal = num;
      achouDir = true;
    } else if (!achouAcel) {
      acelVal = num;
      achouAcel = true;
      break;
    }
    token = strtok(nullptr, ",; ");
  }

  if (achouDir) {
    int angulo = calcularAnguloServo(dirVal);
    meuServo.write(angulo);
  }

  if (achouAcel) {
    aplicarAcelerador(acelVal);
  }

  Serial.print("Payload: ");
  Serial.print(msg);
  Serial.print(" -> Dir=");
  Serial.print(dirVal, 2);
  Serial.print(" | Acel=");
  Serial.println(acelVal, 2);
}

void callbackMqtt(char* topic, byte* payload, unsigned int length) {
  String mensagem = "";
  for (unsigned int i = 0; i < length; i++) {
    mensagem += (char)payload[i];
  }
  mensagem.trim();
  if (mensagem.length() > 0) {
    interpretarPayload(mensagem);
  }
}

void conectarWiFi() {
  if (WiFi.status() == WL_CONNECTED) return;

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Conectando ao Wi-Fi ");
  Serial.print(WIFI_SSID);

  while (WiFi.status() != WL_CONNECTED) {
    delay(400);
    Serial.print(".");
  }

  Serial.println();
  Serial.print("Wi-Fi conectado! IP: ");
  Serial.println(WiFi.localIP());
}

void reconectarMqtt() {
  while (!mqttClient.connected()) {
    Serial.print("Conectando ao MQTT ");
    Serial.print(MQTT_SERVER);
    Serial.print("...");

    String clientId = "ESP32_Carrinho_" + String((uint32_t)ESP.getEfuseMac(), HEX);
    if (mqttClient.connect(clientId.c_str())) {
      Serial.println(" conectado!");
      mqttClient.subscribe(MQTT_TOPIC);
      Serial.print("Assinado topico: ");
      Serial.println(MQTT_TOPIC);
    } else {
      Serial.print(" falhou (rc=");
      Serial.print(mqttClient.state());
      Serial.println("), tentando em 2s");
      stopMotor();
      delay(2000);
    }
  }
}

void setup() {
  Serial.begin(115200);
  delay(400);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(EN, OUTPUT);

  meuServo.attach(SERVO_PIN, 500, 2400);
  meuServo.write(ANGULO_CENTRO);
  stopMotor();

  conectarWiFi();
  mqttClient.setServer(MQTT_SERVER, MQTT_PORT);
  mqttClient.setCallback(callbackMqtt);
}

void loop() {
  conectarWiFi();
  if (!mqttClient.connected()) {
    reconectarMqtt();
  }
  mqttClient.loop();
}
```
# Código Volante(Final): #

```
#include <WiFi.h>
#include <PubSubClient.h>
#include <ESP32Servo.h>
#include <math.h>

// Configurações Wi-Fi e MQTT
const char* WIFI_SSID   = "projetoIntegrador";
const char* WIFI_PASS   = "integrador";
const char* MQTT_SERVER = "192.168.0.101";
const int   MQTT_PORT   = 1883;
const char* MQTT_TOPIC  = "dados_volante";

WiFiClient espClient;
PubSubClient mqttClient(espClient);
Servo meuServo;

// Pinos da Ponte H, Servo e LED de status Wi-Fi
const int IN1 = 27;
const int IN2 = 26;
const int EN  = 13;
const int SERVO_PIN = 5;
const int LED_WIFI  = 2; // Ajuste caso o LED azul da sua placa use outro pino

// Calibração do Servo e PWM
const int ANGULO_CENTRO   = 54;
const int ANGULO_ESQ      = 97;   // Valor do volante = -1.0 (após ganho)
const int ANGULO_DIR      = 10;   // Valor do volante = +1.0 (após ganho)
const int PWM_MINIMO      = 100;
const float ZONA_MORTA    = 0.05f; // Evita ruído próximo de 0
const float GANHO_VOLANTE = 2.0f;  // Esterço máximo aos 180° se +-1.0 = +-360° (use 4.0f se +-1.0 = +-720°)

int ajustarPwmMinimo(int valorBruto) {
  if (valorBruto <= 0) return 0;
  return map(valorBruto, 1, 255, PWM_MINIMO, 255);
}

void stopMotor() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  analogWrite(EN, 0);
}

// Converte eixo de -1.0 (esquerda) a +1.0 (direita) para ângulo do servo
int calcularAnguloServo(float direcao) {
  direcao = constrain(direcao, -1.0f, 1.0f);
  if (fabs(direcao) < ZONA_MORTA) {
    return ANGULO_CENTRO;
  }

  if (direcao < 0.0f) {
    // -1.0 -> ANGULO_ESQ (97), 0.0 -> ANGULO_CENTRO (54)
    float fator = (-direcao); // 0.0 a 1.0
    return (int)round(ANGULO_CENTRO + fator * (ANGULO_ESQ - ANGULO_CENTRO));
  } else {
    // 0.0 -> ANGULO_CENTRO (54), +1.0 -> ANGULO_DIR (10)
    float fator = direcao; // 0.0 a 1.0
    return (int)round(ANGULO_CENTRO + fator * (ANGULO_DIR - ANGULO_CENTRO));
  }
}

// Aplica acelerador: > 0 frente (0..1), < 0 ré (0..-1), 0 parado
void aplicarAcelerador(float acelerador) {
  acelerador = constrain(acelerador, -1.0f, 1.0f);

  if (fabs(acelerador) < ZONA_MORTA) {
    stopMotor();
    return;
  }

  int valorBruto = (int)round(fabs(acelerador) * 255.0f);
  int pwm = ajustarPwmMinimo(valorBruto);

  if (acelerador > 0.0f) {
    // Frente
    Serial.println("ta fazendo o comando");
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    analogWrite(EN, pwm);
  } else {
    // Ré
    digitalWrite(IN2, LOW);
    digitalWrite(IN1, HIGH);
    analogWrite(EN, pwm);
  }
}

// Aceita formatos como: "-0.45,0.80" ou "-0.45 0.80" ou "dir:-0.45,acel:0.80"
float extrairValorChave(const String& json, const char* chave) {
  int pos = json.indexOf(chave);
  if (pos < 0) return 0.0f;

  int doisPontos = json.indexOf(':', pos);
  if (doisPontos < 0) return 0.0f;

  int inicio = doisPontos + 1;
  while (inicio < (int)json.length() && (json[inicio] == ' ' || json[inicio] == '"')) {
    inicio++;
  }

  String numeroStr = "";
  while (inicio < (int)json.length()) {
    char c = json[inicio];
    if ((c >= '0' && c <= '9') || c == '-' || c == '+' || c == '.') {
      numeroStr += c;
      inicio++;
    } else {
      break;
    }
  }

  return numeroStr.length() > 0 ? numeroStr.toFloat() : 0.0f;
}

void interpretarPayload(const String& msg) {
  float dirVal = 0.0f;
  float acelVal = 0.0f;

  if (msg.indexOf("volante") >= 0 || msg.indexOf("acelerador") >= 0) {
    dirVal  = extrairValorChave(msg, "volante");
    acelVal = extrairValorChave(msg, "acelerador");
  } else {
    // Fallback caso algum teste envie formato simples tipo "-0.45,0.80"
    String limpa = msg;
    limpa.replace("dir:", "");
    limpa.replace("acel:", "");
    limpa.replace("{", "");
    limpa.replace("}", "");
    limpa.replace("\"", "");
    limpa.trim();

    char buf[80];
    limpa.toCharArray(buf, sizeof(buf));
    char* token = strtok(buf, ",; ");
    if (token != nullptr) {
      dirVal = atof(token);
      token = strtok(nullptr, ",; ");
      if (token != nullptr) {
        acelVal = atof(token);
      }
    }
  }

  float dirAjustada = constrain(dirVal * GANHO_VOLANTE, -1.0f, 1.0f);
  int angulo = calcularAnguloServo(dirAjustada);
  Serial.println(angulo);
  meuServo.write(angulo);
  aplicarAcelerador(acelVal);

  Serial.print("Payload: ");
  Serial.print(msg);
  Serial.print(" -> Dir=");
  Serial.print(dirAjustada, 2);
  Serial.print(" | Acel=");
  Serial.println(acelVal, 2);
}

void callbackMqtt(char* topic, byte* payload, unsigned int length) {
  String mensagem = "";
  for (unsigned int i = 0; i < length; i++) {
    mensagem += (char)payload[i];
  }
  mensagem.trim();
  if (mensagem.length() > 0) {
    interpretarPayload(mensagem);
  }
}

void conectarWiFi() {
  if (WiFi.status() == WL_CONNECTED) {
    return;
  }

  digitalWrite(LED_WIFI, LOW);
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Conectando ao Wi-Fi ");
  Serial.print(WIFI_SSID);

  while (WiFi.status() != WL_CONNECTED) {
    delay(400);
    Serial.print(".");
  }

  Serial.println();
  Serial.print("Wi-Fi conectado! IP: ");
  Serial.println(WiFi.localIP());
}

void reconectarMqtt() {
  while (!mqttClient.connected()) {
    Serial.print("Conectando ao MQTT ");
    Serial.print(MQTT_SERVER);
    Serial.print("...");

    String clientId = "ESP32_Carrinho_2" + String((uint32_t)ESP.getEfuseMac(), HEX);
    if (mqttClient.connect(clientId.c_str())) {
      Serial.println(" conectado!");
      mqttClient.subscribe(MQTT_TOPIC);
      Serial.print("Assinado topico: ");
      Serial.println(MQTT_TOPIC);
    } else {
      Serial.print(" falhou (rc=");
      Serial.print(mqttClient.state());
      Serial.println("), tentando em 2s");
      stopMotor();
      delay(2000);
    }
  }
}

void setup() {
  Serial.begin(115200);
  delay(400);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(EN, OUTPUT);
  pinMode(LED_WIFI, OUTPUT);
  digitalWrite(LED_WIFI, LOW);

  meuServo.attach(SERVO_PIN, 500, 2400);
  meuServo.write(ANGULO_CENTRO);
  stopMotor();

  conectarWiFi();
  mqttClient.setServer(MQTT_SERVER, MQTT_PORT);
  mqttClient.setCallback(callbackMqtt);
}

void loop() {
  conectarWiFi();
  if (!mqttClient.connected()) {
    reconectarMqtt();
  }
  mqttClient.loop();
}
```
