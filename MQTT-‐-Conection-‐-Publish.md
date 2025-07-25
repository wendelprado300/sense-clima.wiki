# **CONNECTION**
Dentro da função principal do programa é onde existe uma função que vai verificar a conexão com o servidor, e a thread HT_Dht_Thread_star que vai fazer a aquisição dos dados do sensor e fazer sua publicação.

<img width="470" height="313" alt="image" src="https://github.com/user-attachments/assets/f154fa1b-300d-4a40-a472-664e9810a9c4" />

É um indicador booleano da estrutura MQTTClient, definido na implementação do cliente MQTT.
Ele verifica se o dispositivo está atualmente conectado ao broker MQTT  131.255.82.115.

Assim de maneira geral, é isso que está acontecendo dentro do loop.

* Verifica se ainda não está conectado ao servidor MQTT.
* Chama HT_FSM_MQTTConnect() → tenta conexão com o broker MQTT.
* Se falhar, imprime erro e espera 5s antes de tentar de novo.
* Quando conecta com sucesso, sai do while e continua o programa.

está é a logica final, e foi implementada visto que o envio dos dados Via Mqtt falhavam após um minuto, foi verificado diversos parametros para aumentar
esse tempo, mas visto que a aplicação não vai ficar publicando dados por mais de um minuto seguido, ao entrar no modo de conservaçãode energia antes desse tempo já era o suficiente para a aplicação funcionar muito bem.  

# **Publish**

foi utilizado dois topicos principais para fazer os envio dos dados para o servidor MQTT. 
<img width="577" height="55" alt="image" src="https://github.com/user-attachments/assets/2a1c7571-839b-423e-9490-f6d3cbe86d6e" />
as informações de humidade e temperatura são armazenadas em um payload, onde será possivel publicar os dados formatados. 
<img width="579" height="278" alt="image" src="https://github.com/user-attachments/assets/0b2710ae-78b8-4fe0-9417-f4a78b1d60bf" />

a função utilizada para publicar os dados é a MQTT_Publish:
foi feita uma pequena alteração para ajudar a entender se os dados estavam sendo publicados. 
Retornado "certo" quando a mesnagem é publicada.
<img width="588" height="422" alt="image" src="https://github.com/user-attachments/assets/4ea7af49-1be8-400c-9354-09ce3a0037fb" />









