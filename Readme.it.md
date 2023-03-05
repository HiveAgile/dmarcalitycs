-----------------------------------

## Che cosa è questo repository?

Questo repository ti consentirà di distribuire **DMARCAliticys**, uno strumento per monitorare i rapporti dmarc della posta e rilevare gli spoofing della posta elettronica.

## Configurazione

Per eseguire questo docker avrai bisogno di un account e-mail da utilizzare per configurare i record DMARC dei domini e così individuare i domini che effettuano spoofing o che non sono autenticati correttamente.

```sh
cd /root/containers
git clone https://github.com/HiveAgile/dmarcalitycs.git
cd dmarcalitycs
```

Regolare le variabili del file `.env` 

```
DMARCALITYCS_HOST=dmarcanalitycs.hiveagile.dev

# ACCOUNT IMAP
IMAPSERVER=mail.hiveagile.club
ACCOUNT=reports@hiveagile.club
PASSWORD=lapassword
```



### `DMARCALITYCS_HOST`

Questa variabile indica il sottodominio dove verrà eseguito **DMARCAlitycs**, ricordati di puntare prima del record DNS di tipo A per farlo funzionare.

### `ACCOUNT IMAP`

Nella sezione di configurazione IMAP dovrai aggiungere i dati di accesso alla tua casella di posta.

## L'utilizzo

Una volta modificato il file `.env` pueddes eseguire il contenitore come solito.

```
cd /root/containers/dmarcalitycs
docker-compose build
docker-compose up -d
```



### Configurazione dello SPF per il repoting

In questo esempio vedremo l'esempio di configurazione del dominio.com useremo l'account per inviare i rapporti ruf e rua a reports@hiveagile.club nel tuo caso dovresti usare un account del tuo dominio.

```
"v=DMARC1;" "p=quarantine;" "pct=100;" "rua=mailto:reports@hiveagile.club;" "ruf=mailto:reports@hiveagile.club"
```

**Esempio di configurazione di dominio.com:**

![](https://tva1.sinaimg.cn/large/e6c9d24egy1h2fadcyz4sj21ny0u0wi7.jpg)





## Convalida di un dominio esterno

Configurando un SPF con un indirizzo di report diverso dall'origine del dominio. **[RFC 7489](https://tools.ietf.org/html/rfc7489#section-7.1)** definisce che un registro di convalida esterno deve essere creato nel dominio dove vengono ricevuti i report.


Valore TXT da aggiungere a reports@**hiveagile.club** dominio **dominio.com**





> **dominio.com**._report.  \_dmarc.hiveagile.club
>
> **Valore:**  v=DMARC1;



Dove **dominio.com** è convalidato in **dominio.com**  ._report. \_dmarc.hiveagile.club

![image-20220520172308051](https://tva1.sinaimg.cn/large/e6c9d24egy1h2fa8r3zzqj21p00t8tbx.jpg)

## Aggiornamenti automatici (Opzionale)

Puoi usare watchtower che aggiorna tutti i contenitori che sono come ultimo boot

Questo è qualcosa che uso in tutte le app ma non è necessario installarlo ogni volta

```
docker run -d \
    --name watchtower \
    -v /var/run/docker.sock:/var/run/docker.sock \
    containrrr/watchtower -i 30
```





## Invito al mio Canale.

Sei invitato al mio canale Telegram, dove pubblico altre soluzioni come questa.

![Telegram-icon](https://tva1.sinaimg.cn/large/008i3skNgy1guctnvd002j600w00w0r202.jpg)https://t.me/aitorroma

----------------------------------------------------------

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/J3J64AN17)