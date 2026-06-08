&nbsp;
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)">
    <img alt="FG TELECOM LTDA" src="img/logo.png" width="300px">
  </picture>
</p>
<h3 align="center">BOT DE MONITORAMENTO NO TELEGRAM E WHATSAPP</h3>
<p align="center">
  Qualquer duvida basta entrar em contato através de uma de nossas redes sociais 
</p>
<p align="center">
  <a href="https://fgtelecom.psi.br/">FGtelecom.psi.br</a> |
  <a href="mail:contato@fgtelecom.psi.br">Contato@fgtelecom.psi.br</a> |
  <a href="https://t.me/@Carlos_M_K">Telegram</a>
</p>
<br/>
<p align="center">
  <img src="img/telegram.png" width="800"/>
</p>
<hr/>


## CONEXÃO


O TOKEN_BOT DEVE SER SUBSTITUIDO PELO TOKEN DO BOT CRIADO USANDO O (BotFather): TOKEN_BOT


O ID_GRUPO DEVE SER SUBSTITUIDO PELO ID DO GRUPO QUE ESTA O BOT CRIADO: ID_GRUPO

<hr/>

## MENSAGENS


O NOME DA TORRE DEVE SER SUBSTITUIDO PELO NOME DA TORRE OU EQUIPAMENTO QUE SERÁ MONITORADO ATRAVÉS DA FUNÇÃO (Netwatch) DO MIKROTIK: NOME DA TORRE


O IP DA TORRE MONITORADA DEVE SER SUBSTITUIDO PELO IP DO EQUIPAMENTO QUE SERÁ MONITORADO ASSIM FACILITANDO A IDENTIFICAÇÃO DO EQUIPAMENTO: IP DA TORRE MONITORADA

ABAIXO ESTA OS SCRIPTS DE MONITORAMENTO ATRAVÉS DO (Netwatch) NO MIKROTIK

## EQUIPAMENTO OFFLINE:
```
/tool fetch output=none url="https://api.telegram.org/botTOKEN_BOT/sendMessage?chat_id=ID_GRUPO&text=%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4%0A%0ANOME DO EQUIPAMENTO:%0ANOME DA TORRE%0A%0AIP:+IP DA TORRE MONITORADA%0A%0AStatus:+Offline"
```

## EQUIPAMENTO ONLINE:
```
/tool fetch output=none url="https://api.telegram.org/botTOKEN_BOT/sendMessage?chat_id=ID_GRUPO&text=%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2%0A%0ANOME DO EQUIPAMENTO:%0ANOME DA TORRE%0A%0AIP:+IP DA TORRE MONITORADA%0A%0AStatus:+Online"
```

CODIGOS PARA ENVIAR PARA O WHATSAPP ATRAVES DO BOT GRATUITO CALL ME BOT 

## EQUIPAMENTO OFFLINE:
```
/tool fetch output=none url="https://api.callmebot.com/whatsapp.php?phone=NUMRO DE CONTATOapikey=API CALL ME BOT&text=%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4%0A%0ANOME DO EQUIPAMENTO:%0ANOME DA TORRE%0A%0AIP:+IP DA TORRE MONITORADA%0A%0AStatus:+Offline"
```

## EQUIPAMENTO ONLINE:
```
/tool fetch output=none url="https://api.callmebot.com/whatsapp.php?phone=NUMRO DE CONTATO&apikey=API CALL ME BOT&text=%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2%0A%0ANOME DO EQUIPAMENTO:%0ANOME DA TORRE%0A%0AIP:+IP DA TORRE MONITORADA%0A%0AStatus:+Online"
```


<hr/>

## MONITORAMENTO DE CLIENTES PPPoE

ESSES SCRIPTS DEVE SER SUBSTITUIDO SOMENTE O TOKEN_BOT E ID_GRUPO POIS IP E PPPoE SÃO FORNECIDOS AUTOMATICAMENTE PELO MIKROTIK. ESSES SCRIPTS DEVEM SER COLOCADOS NO (Profiles) PADRÃO DO SERVIDOR PPPoE 


## CLIENTES OFFLINE:
```
/tool fetch output=none url="https://api.telegram.org/botTOKEN_BOT/sendMessage?chat_id=ID_GRUPO&text=%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4-%F0%9F%94%B4%0A%0APPPoE:+$user%0AIP:+$"remote-address"%0AStatus:+Offline"
```


## CLIENTES ONLINE:
```
/tool fetch output=none url="https://api.telegram.org/botTOKEN_BOT/sendMessage?chat_id=ID_GRUPO&text=%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2-%F0%9F%9F%A2%0A%0APPPoE:+$user%0AIP:+$"remote-address"%0AStatus:+Online"
```

<hr/>

## OUTROS

ABAIXO ESTA UM SCRIPT DE TESTE E TAMBEM UMA URL PARA CONSULTAR INFORMAÇÕES COMO ID DO BOT E ID DO GRUPO 


## URL DE TESTE DE ENVIO:
```
/tool fetch "https://api.telegram.org/botTOKEN_BOT/sendMessage?chat_id=ID_GRUPO&text=TestandoEnvio" keep-result=no;
```
## URL PARA CONSULTAR INFORMAÇÕES DO BOT:

```
https://api.telegram.org/botTOKEN_BOT/getUpdates
```
