DHT22 especificações de operação

estudos do datashhet para transmissão dos dados, estrutura com 5 bytes para envio dos dados.

estrutura dos dados 16 bits para humidade, 16 bits para temperatura, e mais 8 para checksum. 
com esta comunicação acontecendo com um só fio para comunicação de dados, a diferença de um bit "0" para um bit "1" vai ser através da duração do pulso.

Pulso High

BIT 0 ---> 26-28 us.
bit 1 ---> 70 us.

![image](https://github.com/user-attachments/assets/ba22ff32-8fee-4762-a583-4af571c262d1)

verificando na documentação do HTNB32L  existem algumas GPios dedicadas a comunicação I2C, acredito que posso usar  as GPIO 04 e 05, mas precisa ver as diferenças da SCL e SDA( acredito que use a Serial Data)