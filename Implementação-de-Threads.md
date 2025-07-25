A principio vai ser desenvolvido duas Threads, uma para o DHT22 

![image](https://github.com/user-attachments/assets/21ae44c1-543c-4796-bf4b-b7eaa1c3fdae)


e uma para o envio dos dados via MQTT


![image](https://github.com/user-attachments/assets/2955b9e4-8e4e-4f17-b88b-bb9028a39a84)

checando se a Thread do envio dos dados MQTT recebe os dados da Thread do sensor DHT, ajustando os dados para fazer os envio dos dados 
de humidade e temperatura. 

## ### HT_Dht22Thread(void *arg)
esse é a thread final de leitura do sensor, que já envia os dados via MQTT onde ela recebe esses dados direto da DhtRead, esses dados passam por uma pequena formatação para separar os valores utilizando o tipo Int e feito seu print de modo organizado.Após isso os dados são enviados separadamente via MQTT. Existe um While para controle de quantos valores vão ser enviados no caso foi utilizado 5 valores, ou seja, serão enviados 5 dados de humidade e 5 de temperatura. 
<img width="800" height="827" alt="image" src="https://github.com/user-attachments/assets/67fd4c94-14e8-4874-8f2b-f26c770d2279" />






