# Documentação do Projeto

## 🔧 Especificações da Tarefa

Este projeto tem como objetivo o desenvolvimento de um firmware para controle de uma luminária inteligente (SmartLamp) utilizando:

- Placa **ESP32**
- 1 LED (controlado por PWM)
- 1 LDR (sensor de luminosidade)

[Imagem do circuito montado](https://github.com/user-attachments/assets/739bc6e4-0d3a-48f9-a6a2-81212b6615d8)

### 💻 Ferramentas Utilizadas

- **Arduino IDE** para desenvolvimento do firmware
- Comunicação via **Monitor Serial** (Ctrl + Shift + M)
- Código base: `smartlamp.ino`

### 🔌 Montagem dos Componentes

| Componente | Pino ESP32 |
|------------|------------|
| LED        | GPIO 18    |
| LDR        | GPIO 34 (analógico) |
| GND        | Compartilhado entre LED e LDR |

### 📦 Requisitos do Sistema

- Driver do ESP32 (CP210x) instalado  
  - Em sistemas Linux, o driver pode ser reiniciado com:  
    ```bash
    sudo modprobe cp210x
    ```

---

## 🧠 Comportamento Esperado

O firmware deve ser capaz de interpretar comandos pela **porta serial** com as seguintes funcionalidades:

### Comandos Reconhecidos

| Comando           | Função |
|------------------|--------|
| `SET_LED X`      | Define intensidade do LED (X de 0 a 100) |
| `GET_LED`        | Retorna intensidade atual do LED |
| `GET_LDR`        | Retorna valor atual do sensor de luminosidade (LDR) |

### Respostas Esperadas

| Entrada                     | Saída                           |
|----------------------------|---------------------------------|
| `SET_LED X` (0 ≤ X ≤ 100)  | `RES SET_LED 1`                |
| `SET_LED X` (inválido)     | `RES SET_LED -1`               |
| `GET_LED`                  | `RES GET_LED Y` (Y = valor atual) |
| `GET_LDR`                  | `RES GET_LDR Z` (Z = valor lido) |
| Qualquer outro comando     | `ERR Unknown command.`         |

---

## 🧪 Desenvolvimento do Firmware

O firmware foi desenvolvido a partir do template fornecido no repositório e ajustado para os pinos e componentes definidos. Foi necessário ajustar a intensidade do LED para que trabalhe com valores normalizados entre **0 e 255** (resolução de 8 bits para PWM), enquanto os comandos utilizam a escala de **0 a 100**.

---

## 🔍 Descrição do Funcionamento do Firmware

O firmware da **SmartLamp** foi desenvolvido utilizando a **linguagem C++** na **plataforma Arduino IDE**, com foco no controle de um LED e leitura de um sensor LDR via comandos enviados pela porta serial. A seguir, descrevemos a lógica implementada no código.

### 1. 🛠️ Inicialização (`setup`)

- A comunicação serial é configurada com uma taxa de 9600 baud para permitir a troca de comandos com o computador.
- O LED é configurado para ser controlado via **PWM (Pulse Width Modulation)** usando o canal 0 do ESP32 com frequência de 5kHz e resolução de 8 bits (0 a 255).
- O pino do sensor LDR é definido como entrada analógica.
- A intensidade inicial do LED é ajustada para **10%**.
- Uma mensagem de inicialização é enviada via serial indicando que o sistema está pronto.

### 2. 🔁 Loop Principal (`loop`)

- O programa verifica constantemente se há dados disponíveis na porta serial.
- Quando um comando é recebido, ele é lido até a quebra de linha (`\n`) e passado para uma função responsável por processar e responder ao comando.

### 3. 💬 Processamento de Comandos

Os seguintes comandos são interpretados:

- `SET_LED X`: Atualiza a intensidade do LED, onde `X` deve estar entre 0 e 100. Se o valor for válido, o LED é ajustado e uma resposta de sucesso é enviada. Caso contrário, uma resposta de erro é retornada.
  
- `GET_LED`: Retorna a intensidade atual do LED na escala de 0 a 100.
  
- `GET_LDR`: Faz a leitura do sensor LDR, normaliza o valor bruto para uma escala de 0 a 100 e envia a resposta.
  
- Qualquer outro comando resulta em uma mensagem de erro padrão indicando comando desconhecido.

### 4. 💡 Controle do LED (`ledUpdate`)

- A intensidade informada (0 a 100) é convertida para a escala de PWM (0 a 255).
- O valor convertido é aplicado ao canal PWM correspondente ao pino do LED.
- A intensidade atual é armazenada para referência em futuras consultas (`GET_LED`).

### 5. 🌞 Leitura do LDR (`ldrGetValue`)

- O valor analógico bruto do LDR é lido (normalmente entre 0 e 4095).
- Esse valor é limitado a um valor máximo configurável (default: 4000).
- Em seguida, é mapeado para uma escala de 0 a 100, facilitando a leitura e interpretação via serial.

---

## ✅ Considerações

- O firmware responde todos os comandos com mensagens específicas de sucesso ou erro, facilitando a depuração via Monitor Serial.
- O uso de PWM com resolução de 8 bits oferece controle preciso da intensidade do LED.
- A leitura do LDR é normalizada para permitir decisões futuras baseadas em luminosidade ambiente.

## Autores da tarefa
### Todos os Autores contribuíram para o desenvolvimento do protótipo e do firmware. A máquina utilizada para o desenvolvimento do Firmware foi a do Lucas França mas com a colaboração de todos os autores. 
- Lucas Eduardo Siqueira dos Santos - Desenvolvimento do Firmware e escrita da Wiki
- Lucas de Oliveira França -  Desenvolvimento do Firmware
- Mateus de Jesus Santos -  Desenvolvimento do Protótipo e Auxílio no Firmware


