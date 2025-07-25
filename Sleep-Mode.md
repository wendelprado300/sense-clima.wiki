Modo de economia de energia,Ele desliga partes do sistema para reduzir o consumo energético.
Visto que o nosso dispositivo vai usar uma bateria, a idéia que ele possa enviar os dados por mais tempo possivel.

<img width="682" height="491" alt="image" src="https://github.com/user-attachments/assets/d83e32e7-c1b1-4cc7-878e-51d2ac79e5c8" />


slpManSetPmuSleepMode(true, mode, false)--> Configura o PMU para o modo desejado (hibernação), aguardando permissão

slpManPlatVoteEnableSleep --> Libera o sono após o módulo sinalizar "ok"

 slpManDeepSlpTimerStart  ---> define o tempo de hibernação, e foi utilizado um tempo fixo de 1 minuto. 


dentro dos arquivos é possivel visualizar os tipos de modos de sono/hibernação : 
<img width="459" height="201" alt="image" src="https://github.com/user-attachments/assets/9e3d37d6-7e09-472b-8504-3726a78270e0" />

e foi utilizado o SLP_HIB_STATE que é o estado mais profundo, e também que ao acordar, realiza o boot do sistema desde o começo. 

A chamada da função ocorre logo após a publicação dos cinco dados de humidade e temperatura. 
<img width="328" height="68" alt="image" src="https://github.com/user-attachments/assets/0d05bf59-ba14-4cfb-bcbc-0afdfded79eb" />





