# 📝 Especificações da Tarefa
Esta atividade tem como objetivo compilar o driver mínimo (probe.c).

## 🎯 Objetivo Final
Exibir a seguinte mensagem no dmesg ao conectar o dispositivo na porta USB:

makefile
Copy
Edit
SmartLamp: Dispositivo conectado ...
Isso indica que o driver foi carregado corretamente no momento da inserção.

## 🔧 Passo a Passo
Editar o Makefile

Altere o valor da variável obj-m para:

makefile
Copy
Edit
obj-m := probe.o
Identificar o Dispositivo USB

### Execute o comando:


lsusb
Anote o Vendor ID e o Product ID do dispositivo SmartLamp (ESP32).

Definir IDs no Código

No arquivo probe.c, adicione ou atualize as definições:

<br>
#define VENDOR_ID   0x10c4  // Substitua pelo Vendor ID correto
<br>
#define PRODUCT_ID  0xea60  // Substitua pelo Product ID correto
<br>
Compilar o Módulo

### No terminal, execute:

make
<br>
Se compilado com sucesso, o arquivo probe.ko será gerado.

### Inserir o Módulo no Kernel

Execute:
sudo insmod probe.ko <br>
Verificar a Mensagem no Kernel

Para monitorar as mensagens do kernel em tempo real, execute:

sudo dmesg -w
Conecte o dispositivo USB e verifique se a mensagem de conexão aparece.

<br>
### Autores da tarefa

Bruno Rios
<br>
Lucas Araújo
