

![image-20210506104427925](https://tva1.sinaimg.cn/large/008i3skNgy1gq8sv4q7cqj303k03kweo.jpg)



### ¿Que es este repositorio?

Este repositorio te permitirá desplegar **DMARCAliticys** una herramienta para monitorizar los informes dmarc del correo y poder detectar los spofings del correo electrónico. 

![](https://tva1.sinaimg.cn/large/e6c9d24egy1h2fagmpftsj20u018a40r.jpg)

## Configuración

Para ejecutar este docker vas a necesitar una cuenta de correo que usarás para configurar los registros DMARC de los dominios y poder así localizar los dominios que realizan spofing o que no están bien autenticados.

```sh
cd /root/containers
git clone https://github.com/HiveAgile/dmarcalitycs.git
cd dmarcalitycs
```

Ajustar las variables del fichero `.env` 

```
DMARCALITYCS_HOST=dmarcanalitycs.hiveagile.dev

# IMAP ACCOUNT
IMAPSERVER=mail.hiveagile.club
ACCOUNT=reports@hiveagile.club
PASSWORD=lapassword
```



### `DMARCALITYCS_HOST`

Está variable indica el subdominio donde estará funcionando **DMARCAlitycs**, recuerda apuntar previamente el registro DNS de tipo A para que te funcione.

### `IMAP ACCOUNT`

En la sección de configuración de IMAP deberás añadir los datos de acceso a tu cuenta de correo.

## USO

Una vez editado el fichero `.env` puesdes ejecutar el contenedor como normalmente.

```
cd /root/containers/dmarcalitycs
docker-compose build
docker-compose up -d
```



### Configuración de SPF para repoting

En este ejemplo veremos la configuración de ejemplo de dominio.com usaremos la cuenta para enviar los informes ruf y rua a reports@hiveagile.club en vuestro caso deberíais usar una cuenta de vuestro dominio.

```
"v=DMARC1;" "p=quarantine;" "pct=100;" "rua=mailto:reports@hiveagile.club;" "ruf=mailto:reports@hiveagile.club"
```

**Ejemplo de configuración del dominio.com:**

![](https://tva1.sinaimg.cn/large/e6c9d24egy1h2fadcyz4sj21ny0u0wi7.jpg)





## Validación de dominio externo

Al configurar un SPF con una dirección de report diferente al dominio origen el **[RFC 7489](https://tools.ietf.org/html/rfc7489#section-7.1)** define que se debe crear un registro de validación externa en el dominio donde se reciven los informes.



Valor TXT a añadir para reports@**hiveagile.club** dominio **dominio.com**




> **dominio.com**._report.\_dmarc.hiveagile.club
>
> **Value:**  v=DMARC1;



Donde **dominio.com** se valida en **dominio.com**._report.\_dmarc.hiveagile.club

![image-20220520172308051](https://tva1.sinaimg.cn/large/e6c9d24egy1h2fa8r3zzqj21p00t8tbx.jpg)

## Actualizaciones automáticas (Opcional)

Puedes usar watchtower que actualiza todos los contenedores que estan como latest

Esto es algo que pongo en todas las aplicaciones pero no hace falta que se instale cada vez.

```
docker run -d \
    --name watchtower \
    -v /var/run/docker.sock:/var/run/docker.sock \
    containrrr/watchtower -i 30
```





## Invitación a mi Canal.

Estás invitado a mi canal de telegram, donde publico más soluciones como esta.

![Telegram-icon](https://tva1.sinaimg.cn/large/008i3skNgy1guctnvd002j600w00w0r202.jpg)https://t.me/aitorroma

----------------------------------------------------------

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/J3J64AN17)
