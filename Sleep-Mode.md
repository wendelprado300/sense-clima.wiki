Modo de economia de energia,Ele desliga partes do sistema para reduzir o consumo energético.
Visto que o nosso dispositivo vai usar uma bateria, a idéia que ele possa enviar os dados por mais tempo possivel.

<img width="682" height="491" alt="image" src="https://github.com/user-attachments/assets/d83e32e7-c1b1-4cc7-878e-51d2ac79e5c8" />


slpManSetPmuSleepMode(true, mode, false)--> Configura o PMU para o modo desejado (hibernação), aguardando permissão

slpManPlatVoteEnableSleep --> Libera o sono após o módulo sinalizar "ok"

 slpManDeepSlpTimerStart  ---> define o tempo de hibernação, e foi utilizado um tempo fixo de 1 minuto. 



