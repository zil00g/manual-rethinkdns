# Manual RethinkDNS

Manual de instalación y configuración de RethinkDNS en Android sin root, para proteger el teléfono frente al spyware, las apps de vigilancia y la telemetría.

Autor: zil00g
Versión del manual: 29-11-2026
Versión de RethinkDNS: v0.5.8 (GitHub, versionCode 30000070 en arm64)

## Índice

0. [Cómo usar este manual](#0-cómo-usar-este-manual)
1. [Instalación](#1-instalación)
2. [Configuración básica](#2-configuración-básica)
3. [Reglas que ya trae la app](#3-reglas-que-ya-trae-la-app)
4. [Reglas para las apps que tenemos](#4-reglas-para-las-apps-que-tenemos)
5. [Tipos de amenazas y cómo protegerse](#5-tipos-de-amenazas-y-cómo-protegerse)
6. [Listas de indicadores: de dónde salen y cómo se preparan](#6-listas-de-indicadores-de-dónde-salen-y-cómo-se-preparan)
7. [Comprobación y búsqueda de apps espía](#7-comprobación-y-búsqueda-de-apps-espía)
8. [Consumo con la app siempre encendida](#8-consumo-con-la-app-siempre-encendida)
9. [Antes de compartir una copia](#9-antes-de-compartir-una-copia)
10. [Bibliografía](#10-bibliografía)
- [Anexo A: Batería según el fabricante](#anexo-a-batería-según-el-fabricante)

## 0. Cómo usar este manual

Este manual se puede seguir de dos formas.

La forma básica solo necesita el teléfono. Son los temas 1 a 5 y con ellos se obtiene una protección básica del teléfono.

La forma avanzada necesita además un ordenador con Linux y ADB, que es la herramienta para manejar el teléfono desde el ordenador. Es el tema 6 y algunas partes de los temas 4, 7 y 9, y sirve para cargar miles de reglas de golpe y para mirar las apps más a fondo.

Cada apartado empieza diciendo para qué sirve, cuánto se tarda y qué hace falta. Después vienen los pasos, uno detrás de otro y con su captura, y al final una comprobación para saber que todo ha ido bien. Las explicaciones largas están dentro de Más detalle, que se puede abrir o saltar.

Los nombres de las pantallas son los que salen en la app en castellano. Alguna opción sale en inglés porque la app no la tiene traducida, y en ese caso se escribe tal cual. Cuando se pone Configurar, DNS, quiere decir que se pulsa Configurar y luego DNS.

Las capturas están anonimizadas y donde hacía falta llevan datos de ejemplo.

### Pasos mínimos

Estos son los pasos mínimos para dejar el teléfono protegido, en este orden. Se tarda unos 45 minutos y la lista sirve para seguir el orden.

- [ ] Instalar la versión de GitHub y comprobar la firma, apartado 1.2.
- [ ] Importar la copia `RethinkDNS_IOC_todo`, apartado 5.3. Se hace ahora porque restaurar borra la configuración que hubiera.
- [ ] Quitar las restricciones de batería, anexo A.
- [ ] Hacer la configuración básica, tema 2.
- [ ] Activar las listas en el dispositivo, apartado 3.1.
- [ ] Activar las reglas globales 6 y 8, apartado 3.2.
- [ ] Comprobar que `copy9.com` no carga, apartado 7.1.
- [ ] Revisar las tres pantallas de apps espía, apartado 7.2.

Cuando esté hecho, el tema 4 sirve para ir quitando la telemetría de las apps poco a poco.

![](docs/img/configurar.png)

## 1. Instalación

### 1.1 Qué versión instalar

Para qué sirve: saber por qué se instala la versión de GitHub y no la de Google Play.
Tiempo: 2 minutos de lectura.

RethinkDNS se puede descargar de GitHub, de Google Play y de F-Droid. En este manual se usa la de GitHub, y hay dos motivos para ello.

El primero es que la versión de Play no tiene las listas de bloqueo en el dispositivo, que son las que mantiene la propia app y se actualizan solas. Con la de Play solo se puede filtrar usando el DNS de Rethink.

El segundo es que la versión de Play lleva dentro Google Crashlytics y tiene activado por defecto el envío de errores a Firebase, que son servicios de Google. La de GitHub no lleva nada de esto.

La de F-Droid tampoco lleva nada de Google, pero va firmada con otra clave y las actualizaciones tardan más en llegar.

```mermaid
flowchart TD
    A["¿Qué versión instalar?"] --> B{"¿Se quieren listas<br/>en el dispositivo?"}
    B -->|Sí| C{"¿Se quieren actualizaciones<br/>directas del desarrollador?"}
    B -->|"No importa"| P["Google Play<br/>lleva Crashlytics"]
    C -->|Sí| G["GitHub<br/>la recomendada"]
    C -->|"No importa esperar"| F["F-Droid<br/>otra clave de firma"]
```

<details>
<summary>Más detalle</summary>

Todo esto se ha comprobado en el código fuente de la versión 0.5.8. En el archivo `app/build.gradle.kts` se definen tres versiones, `website` para GitHub, `play` para Google Play y `fdroid` para F-Droid, y en el código la app mira cuál es antes de activar algunas funciones.

En la de Play, cuando se intentan descargar las listas locales, la app da un error de versión no soportada. La opción tampoco aparece en los ajustes de DNS, y si había listas descargadas las borra.

Además se revisaron los dos APK con las firmas de Exodus Privacy, con el método del apartado 4.7. En el de Play aparece Google CrashLytics y en el de GitHub no aparece ningún rastreador.

</details>

Si ya se tiene instalada la de Play se hace lo siguiente.

1. Se hace una copia de seguridad en Configurar, Ajustes, Copia de seguridad y restauración, Respaldo.
2. Se desinstala la de Play.
3. Se instala la de GitHub como se explica en el apartado 1.2.
4. Se restaura la copia.

Hay que desinstalar antes porque Android no deja instalar encima una versión con un número de compilación más bajo. En la versión 0.5.8 para teléfonos arm64 la de GitHub tiene el 30000070 y la de Play llegó al 30000074, siempre un poco por delante.

Hay que tener cuidado con Google Play. En el teléfono de las pruebas se instaló la versión de GitHub y casi un mes después Play la cambió por la suya sin avisar.

Pasa porque las dos van firmadas con la misma clave y la de Play tiene un número más alto, así que Play lo trata como una actualización normal. Las reglas propias se mantuvieron, pero las listas en el dispositivo dejaron de funcionar.

Para saber qué versión hay instalada se entra en Configurar, Ajustes, Copia de seguridad y restauración. Abajo aparece la versión, la de GitHub termina en (website) y la de Play en (Play).

Para que no vuelva a pasar, en la ficha de RethinkDNS dentro de Google Play se pulsa el menú de los tres puntos y se quita Habilitar actualización automática.

![](docs/img/copia-seguridad.png)

### 1.2 Instalación desde GitHub

Para qué sirve: dejar RethinkDNS instalado, comprobado y funcionando.
Tiempo: 10 minutos.
Qué hace falta: el teléfono, y un ordenador si se quiere comprobar la firma desde ahí.

1. Se descarga el archivo `rethink-<versión>-arm64-v8a.apk` desde la página oficial del proyecto.

   ```
   https://github.com/celzero/rethink-app/releases/latest
   ```

2. Se comprueba la firma del APK desde el ordenador con el siguiente comando.

   ```bash
   keytool -printcert -jarfile rethink-*-arm64-v8a.apk | grep SHA256
   ```

   Tiene que salir exactamente esta huella.

   ```
   1F:32:D4:32:E8:1A:1D:C5:C0:0A:AF:EB:0C:66:36:CD:78:19:96:5D:17:44:20:E5:9D:B9:67:5D:FF:7A:88:E9
   ```

   Si no coincide no se instala. Sin ordenador se puede comprobar con la app AppVerifier.

3. Se copia el APK al teléfono, se abre desde el gestor de archivos y se pulsa Instalar.

4. Se abre RethinkDNS, se salta la presentación y se pulsa INICIAR. Salen dos avisos de VPN, el de Rethink y el de Android, y se aceptan los dos.

   ![](docs/img/inicio-protegido.png)

Comprobación: arriba en la pantalla de inicio de Rethink pone PROTEGIDO.

<details>
<summary>Más detalle</summary>

La firma se comprueba porque una app falsa con permiso de VPN podría ver todo lo que sale del teléfono. Para el archivo que se usó en este manual, `rethink-70-arm64-v8a.apk`, la huella SHA-256 del archivo es `2eb2c79f3c3e87dcaf42f5c43d307fe3665c7e1c8a25c6f966212ee49fb53eeb`.

Casi todos los teléfonos de ahora son arm64. Si se tiene ADB se puede mirar con `adb shell getprop ro.product.cpu.abi`.

Al instalar, Android pide permiso para instalar apps desconocidas desde el gestor de archivos. Se da solo para esta instalación y luego se vuelve a quitar.

La VPN de Rethink es local, el tráfico no se manda a ningún servidor de Rethink sino que se filtra dentro del propio teléfono.

</details>

Si algo falla:
- Android dice que no se puede instalar: estaba instalada la de Play, se sigue el apartado 1.1.
- No se puede instalar por ADB: algunos fabricantes lo bloquean, se instala desde el gestor de archivos.
- Rethink dice que necesita el permiso de red local y no arranca: en las versiones nuevas de Android, si al principio se deniega el permiso de dispositivos cercanos, Rethink apaga la VPN. Se da el permiso en Ajustes, Aplicaciones, RethinkDNS, Permisos y se vuelve a pulsar INICIAR.

## 2. Configuración básica

Para qué sirve: que Rethink no se cierre nunca y que todas las consultas de internet pasen por él y vayan cifradas.
Tiempo: 10 minutos.
Qué hace falta: solo el teléfono.

Antes de empezar se explica cómo funciona. Cada vez que una app quiere conectarse a un sitio primero pregunta su dirección, igual que se busca un número en una agenda. A esa pregunta se le llama consulta DNS, y es ahí donde Rethink corta lo que no se quiere.

```mermaid
flowchart LR
    A["App del teléfono"] -->|"¿Dónde está este sitio?"| R["Rethink"]
    R --> Q{"¿Está en una regla<br/>de bloqueo?"}
    Q -->|Sí| B["Responde 0.0.0.0<br/>y la conexión no sale"]
    Q -->|No| C["Pregunta cifrada a Quad9"]
    C --> D["La app se conecta normal"]
```

1. Se quitan las restricciones de batería a Rethink. Cada fabricante lo tiene en un sitio distinto, en el anexo A está la ruta de cada uno.

   ![](docs/img/bateria-ejemplo.png)

2. Se deja el DNS privado de Android en Automático, en Ajustes, Conexión y compartir o Redes e Internet, DNS privado.

   ![](docs/img/dns-privado.png)

3. En Rethink se entra en Configurar, DNS, Otros DNS y se elige Quad9 Secure por DNS sobre HTTPS.

   ![](docs/img/dns-quad9.png)

4. En la misma pantalla, un poco más abajo, se activa Evitar las fugas de DNS y se desactiva Mostrar el icono del sitio web en los registros de DNS.

   ![](docs/img/dns-avanzado.png)

5. En Configurar, Ajustes se activa Arranque automático al encender. En esa misma pantalla se deja desactivado Programa de estabilidad, que en la versión de Play manda los errores a Firebase.

   ![](docs/img/ajustes-arranque.png)

6. También en Configurar, Ajustes se deja activado Activar el registro en el dispositivo.

   ![](docs/img/ajustes-registros.png)

Comprobación: se reinicia el teléfono y, sin abrir nada, Rethink vuelve a poner PROTEGIDO.

<details>
<summary>Más detalle</summary>

El DNS privado de Android tiene que estar en Automático. Si se deja uno fijo, por ejemplo `dns.quad9.net`, el teléfono se salta Rethink y ninguna regla de dominio funciona, aunque la app siga diciendo PROTEGIDO. No se pierde privacidad porque Rethink ya manda las consultas cifradas.

Se ha elegido Quad9 porque no guarda registros, bloquea por su cuenta dominios de malware y tiene la sede en Suiza. La app permite también DNS sobre TLS, DNSCrypt, Oblivious DoH y el DNS de la propia Rethink.

El icono del sitio web se quita porque para mostrarlo la app descarga el icono de cada dominio desde servicios de fuera, y con eso les está enviando la lista de sitios que se visitan.

Los registros se guardan solo en el teléfono y son la herramienta principal del tema 4.

</details>

Opcional, VPN siempre activa. Android deja marcar Rethink como VPN siempre activa y bloquear las conexiones sin VPN, en Ajustes, VPN. Es lo más seguro porque nada sale del teléfono sin pasar por el filtro.

El problema es que Android solo deja tener una VPN a la vez. Si se usa una VPN de pago se puede meter dentro de Rethink como WireGuard, en Configurar, Proxy.

## 3. Reglas que ya trae la app

### 3.1 Listas de bloqueo en el dispositivo

Para qué sirve: activar las listas que mantiene Rethink y que se actualizan solas.
Tiempo: 5 minutos, mejor con Wi-Fi.

Este apartado solo sirve para la versión de GitHub, en la de Play la opción no aparece.

1. Se entra en Configurar, DNS, Listas de bloqueo en el dispositivo.
2. Se pulsa Descargar. Son unos 60 MB.
3. En la vista Simple se marcan Malware, Scams & phishing, Spam, Spyware y Recommended.
4. Se pulsa Aplicar.
5. Se vuelve a Configurar, DNS y se activa Aviso sobre las actualizaciones de la lista de bloqueo.

Comprobación: en Configurar, DNS la opción de listas en el dispositivo sale como Activado.

Lo recomendable es no marcar dos categorías. Url-shorteners rompe los enlaces acortados y Crypto bloquea Binance, MetaMask o Infura si se usan criptomonedas.

Si la descarga se queda parada a medias es que el sistema está cerrando la app, y hay que revisar la batería con el anexo A.

### 3.2 Reglas globales del cortafuegos

Para qué sirve: conocer las reglas que afectan a todas las apps a la vez y activar las que merecen la pena.
Tiempo: 5 minutos.

Se entra en Configurar, Cortafuegos, Reglas globales para el cortafuegos.

![](docs/img/reglas-globales.png)

Estas son las reglas que hay, lo que hace cada una y lo que se recomienda.

| N.º | Regla | Qué hace | Recomendación |
|----|-------|----------|---------------|
| 1 | Bloquear todas las aplicaciones cuando el dispositivo está bloqueado | Corta internet con la pantalla bloqueada | No, deja de llegar la mensajería |
| 2 | Bloquear cualquier aplicación que no esté en uso | Solo sale a internet la app que está en pantalla | No, rompe las notificaciones y las descargas |
| 3 | Bloquear cuando la aplicación de origen es desconocida | Bloquea lo que no se puede asociar a ninguna app | Probar |
| 4 | Bloquear UDP excepto DNS y NTP | Corta el tráfico UDP | No, rompe las llamadas |
| 5 | Bloquear cuando se omite el DNS | Bloquea conexiones a direcciones que no han pasado antes por el DNS | Probar, ver Más detalle |
| 6 | Bloquear por defecto las aplicaciones recién instaladas | Cada app nueva empieza bloqueada hasta que se le da permiso | Sí |
| 7 | Bloqueo de IPv4 en IPv6 | Experimental | No |
| 8 | Bloquear el tráfico del puerto 80 (HTTP inseguro) | Corta lo que va sin cifrar | Sí, probándolo |
| 9 | Bloquear en la red con límites (móvil) | Corta los datos móviles a todas las apps | Solo para ahorrar datos |
| 10 | Bloquea todo excepto las aplicaciones e IPs que han sido omitidas | Lo bloquea todo menos lo que se permita a mano | No, es para usuarios muy avanzados |
| 11 | Bloquear todas las conexiones al host local | Corta las conexiones dentro del propio teléfono | No, rompe apps como Orbot |

En el teléfono de las pruebas solo está activada la regla 8. En unas semanas ha bloqueado 102 conexiones sin cifrar y no se ha roto nada.

Pulsando el número que sale debajo de cada regla se ve la lista de lo que ha bloqueado. Así se descubrió un servicio en la nube del propio fabricante que llamaba a su servidor cada pocos segundos sin cifrar.

Si una app que se necesita aparece en esa lista y deja de funcionar, se le pone Omisión global en su ficha y el resto del teléfono sigue protegido.

Comprobación: en la pantalla de inicio de Rethink sale el número de reglas globales activadas.

<details>
<summary>Más detalle</summary>

La regla 6 es la que más ayuda a la seguridad. Si alguien instala una app sin permiso, por ejemplo una app espía teniendo el teléfono en la mano, la app no puede mandar nada hasta que se le dé permiso, y Rethink avisa con una notificación.

La regla 5 bloquea las conexiones directas a una dirección IP, que es algo que usa algún spyware para no dejar rastro en el DNS. El problema es que también corta a las apps que llevan su propio DNS o que se conectan por IP, como Tor. Por eso se recomienda probarla y quitarla si algo deja de ir.

</details>

## 4. Reglas para las apps que tenemos

En este tema se explica cómo ver con quién se conecta cada app, cómo decidir qué bloquear sin que se rompa nada y qué telemetría conocida tienen los fabricantes y las apps de mensajería.

La telemetría son los datos de uso que las apps y el sistema mandan a sus empresas, y casi nunca hacen falta para que la app funcione.

### 4.1 Lo que se le puede hacer a una app

Para qué sirve: conocer las opciones que tiene cada app en Rethink.
Tiempo: 2 minutos de lectura.

Se entra en Configurar, Aplicaciones, se busca la app y se pulsa encima.

![](docs/img/ficha-app.png)

En la ficha de cada app hay seis opciones.

- Sin límites: corta o permite la conexión por Wi-Fi.
- Con límites: corta o permite los datos móviles.
- Aislamiento: bloquea todo menos lo que se marque como de confianza para esa app.
- Omitir DNS y cortafuegos: deja a la app sin ningún filtro.
- Omisión global: no se le aplican las reglas globales del apartado 3.2.
- Excluir: saca a la app de Rethink del todo.

Si no se toca nada, la app está permitida y se le aplican todas las reglas. Para este tema se usan sobre todo las dos primeras y Aislamiento.

En la misma ficha está Allow for 15 minutes, que en esta versión sale en inglés. Deja la app permitida durante 15 minutos y luego vuelve sola a como estaba.

### 4.2 Ver las conexiones de una app

Para qué sirve: ver con qué sitios habla una app concreta.
Tiempo: 5 minutos.

1. Se abre la app que se quiere mirar y se usa normal durante unos minutos.
2. En Rethink se entra en Configurar, Registros, DNS.
3. En el buscador se escribe el nombre de la app o parte de un dominio.

   ![](docs/img/registro-dns-bloqueo.png)

4. Para ver las conexiones y no solo las consultas DNS se entra en Configurar, Registros, Red.

   ![](docs/img/registro-red.png)

5. Para ver el resumen de una sola app se entra en su ficha, en Configurar, Aplicaciones. Debajo de las opciones salen los países, los dominios y las direcciones a las que más se ha conectado.

Comprobación: sale una lista de dominios con la hora de cada consulta, y los bloqueados aparecen con la respuesta `0.0.0.0`.

### 4.3 Prueba y error, dejar bloqueado lo que sobra

Para qué sirve: bloquear la telemetría de una app sin que deje de funcionar.
Tiempo: entre 15 y 30 minutos por app.

La idea es mirar con quién habla la app, ir bloqueando lo que sobra de uno en uno y comprobar cada vez que sigue funcionando correctamente.

```mermaid
flowchart TD
    A["Usar la app con todas sus funciones"] --> B["Mirar el registro DNS de la app"]
    B --> C["Elegir un dominio de telemetría"]
    C --> D["Bloquearlo solo para esa app"]
    D --> E{"¿La app sigue<br/>funcionando bien?"}
    E -->|Sí| F{"¿Quedan dominios<br/>por probar?"}
    E -->|No| G["Quitar la regla y apuntarlo<br/>como necesario"]
    G --> F
    F -->|Sí| C
    F -->|No| H["Terminado"]
```

1. Se borran los registros de la app desde su ficha, para empezar de cero.
2. Se usan todas las funciones de la app, por ejemplo iniciar sesión, enviar, recibir, buscar o pagar.
3. Se abre el registro DNS filtrado por esa app, como en el apartado 4.2.
4. Se separan los dominios en cuatro grupos.
   - Necesarios: llevan el nombre de la app o de su servicio y salen al usar alguna función.
   - Telemetría: llevan palabras como analytics, metrics, telemetry, tracking, log, crash, stats, events, beacon o sentry.
   - Publicidad o medición: AppsFlyer, Adjust, Amplitude, Mixpanel, Branch, Crashlytics, doubleclick y parecidos.
   - Dudosos: los que no se sabe qué son.
5. Se pulsa sobre un dominio de telemetría y se abre su detalle. Abajo salen dos interruptores, uno para esa app y otro For all apps. El primero lo bloquea solo para la app y el segundo para todas, se activa el que interese.

   ![](docs/img/detalle-consulta.png)

6. Se vuelve a la app y se prueban otra vez todas sus funciones.
7. Si todo va bien se pasa al siguiente dominio. Si algo falla se quita la última regla y ese dominio se apunta como necesario.
8. Los dudosos se dejan para el final y se prueban igual, de uno en uno.

Comprobación: la app funciona entera y en su registro los dominios de telemetría salen bloqueados.

Con apps que se conectan a muchos sitios se puede hacer al revés, que es más rápido y más estricto. Se pone la app en Aislamiento, se usa, se mira en el registro qué se ha bloqueado y se marca como de confianza solo lo que necesita para funcionar. Se repite hasta que vaya todo.

Si algo falla y no se encuentra el motivo, en la ficha de la app se activa Allow for 15 minutes. Si con eso funciona, el problema viene de alguna regla de Rethink.

<details>
<summary>Más detalle</summary>

Se bloquea de uno en uno porque si se bloquean varios a la vez y algo falla no hay forma de saber cuál ha sido.

Si el mismo dominio de telemetría sale en varias apps se puede bloquear para todas desde Configurar, Cortafuegos, Reglas de IP y puerto, Reglas de dominio.

El comodín `*.ejemplo.com` no incluye `ejemplo.com`, así que para bloquear un dominio entero hacen falta las dos reglas.

En la versión 0.5.8, al pulsar Confiar en la ventana de nueva regla, la regla se guarda pero la ventana no se cierra. Se cierra con el botón de atrás, y si se vuelve a escribir sin cerrarla el texto se añade al que había.

![](docs/img/nueva-regla.png)

</details>

### 4.4 Un ejemplo real con WhatsApp

Para qué sirve: ver el método del apartado 4.3 con una app que tiene casi todo el mundo.

Según Exodus Privacy, WhatsApp no lleva ningún rastreador de otras empresas, pero eso no quiere decir que no mande telemetría. Exodus solo encuentra librerías de terceros y la telemetría de WhatsApp es suya propia, así que solo se ve mirando sus conexiones.

Siguiendo el método del apartado 4.3 salieron estos dominios. Se bloquearon solo para WhatsApp y la app siguió funcionando correctamente.

| Dominio | Qué es |
|---------|--------|
| `acs.whatsapp.com` | Registro anónimo de cómo se usa la app |
| `meta-ohttp-relay-prod.fastly-edge.com` | Servidor intermedio de Meta por el que se manda ese registro |
| `dit.whatsapp.net` | Telemetría |
| `crashlogs.whatsapp.net` | Informes de fallos |
| `sonar-<ciudad>.cdn.whatsapp.net` | Pruebas de velocidad hacia sus servidores |

Se dejó permitido `graph.whatsapp.com` porque si se bloquea pueden dejar de ir los canales y las pegatinas.

Comprobación: con estas reglas se mandan y se reciben mensajes, notas de voz, fotos y llamadas sin problema.

### 4.5 Rastreadores en las apps de mensajería

Para qué sirve: saber antes de instalar qué apps de mensajería llevan rastreadores.

Estos son los rastreadores de otras empresas que encuentra Exodus Privacy en la última versión que ha analizado de cada app, consultado el 29-11-2026.

| App | Rastreadores | Cuáles |
|-----|--------------|--------|
| WhatsApp | 0 | Tiene telemetría propia, ver el apartado 4.4 |
| Telegram | 0 | |
| Signal | 0 | |
| SimpleX | 0 | |
| Google Mensajes | 0 | |
| Element | 2 | Google AdMob, Sentry |
| Snapchat | 2 | Google Firebase Analytics, Mapbox |
| Microsoft Teams | 2 | App Center Crashes, OpenTelemetry |
| Discord | 3 | AppsFlyer, Google Analytics, Sentry |
| Skype | 3 | Adjust, App Center Crashes, OpenTelemetry |
| Instagram | 4 | Facebook Flipper, Facebook Login, Facebook Notifications, Google Analytics |
| Messenger | 5 | Facebook Flipper, Facebook Notifications, Facebook Share, Google Analytics, Mapbox |
| LINE | 6 | Amazon Mobile Analytics, Google AdMob, Google CrashLytics, IAB Open Measurement, Sentry, Taboola |
| Viber | 22 | Más de veinte empresas de publicidad y medición |

Los dominios de estos rastreadores ya se bloquean con la lista de Exodus del apartado 6.4. Para la telemetría propia de cada app hay que usar el método del apartado 4.3, como se hizo con WhatsApp.

### 4.6 Telemetría de los fabricantes

Para qué sirve: bloquear lo que manda el propio sistema del teléfono.

Cada fabricante mete servicios suyos que mandan datos de uso. Esa telemetría no viene de ninguna app que se pueda quitar sino del sistema. El proyecto HaGeZi tiene listas separadas para cada fabricante.

| N.º | Fabricante | Dominios en la lista (29-11-2026) |
|----|------------|-----------------------------------|
| 1 | Samsung | 200 |
| 2 | Xiaomi, Redmi, POCO | 412 |
| 3 | Huawei, Honor | 147 |
| 4 | Oppo, Realme, OnePlus | 535 |
| 5 | Vivo | 304 |
| 6 | Apple, para quien tenga también aparatos de Apple | 99 |

De forma básica, se abre la lista del fabricante en el navegador, con la dirección del apartado 6.3, y se compara con el registro DNS del teléfono del apartado 4.2.

Los dominios que salgan en los dos sitios se bloquean a mano en Configurar, Cortafuegos, Reglas de IP y puerto, Reglas de dominio. Se hace de uno en uno, comprobando que todo sigue funcionando.

De forma avanzada se carga la lista entera con los apartados 6.3 y 6.9.

Hay que tener cuidado porque estas listas también llevan dominios de notificaciones y de actualizaciones del sistema. La de Xiaomi, por ejemplo, lleva `api.xmpush.global.xiaomi.com`, y las de Oppo y Vivo llevan servidores de actualización.

Si se cargan enteras pueden dejar de llegar las notificaciones o las actualizaciones. En el apartado 6.3 se explica cómo apartarlos antes.

### 4.7 Rastreadores que lleva dentro una app

Forma avanzada.

Para qué sirve: saber qué rastreadores lleva una app aunque todavía no se hayan conectado.
Tiempo: 5 minutos por app.
Qué hace falta: el ordenador con ADB y el archivo de Exodus del apartado 6.4.

1. Se saca el APK de la app. Se cambia `com.ejemplo.app` por el nombre del paquete de la app.

   ```bash
   P=com.ejemplo.app
   mkdir -p ~/rethink_listas/apk && cd ~/rethink_listas/apk
   for a in $(adb shell pm path $P | sed 's/^package://'); do adb pull "$a" .; done
   ```

2. Se sacan los nombres de las clases que lleva dentro.

   ```bash
   mkdir -p dex && for f in *.apk; do python3 -I -m zipfile -e "$f" "dex/${f%.apk}"; done
   cat dex/*/classes*.dex | grep -a -o -E 'L[a-z0-9_]+(/[A-Za-z0-9_$]+)+' | tr '/' '.' | sed 's/^L//' | sort -u > clases.txt
   ```

3. Se comparan con las firmas de código de Exodus.

   ```bash
   jq -r '.trackers[]|select(.code_signature!="")|[.name,.code_signature]|@tsv' ~/rethink_listas/fuentes/trackers.json > firmas_codigo.tsv
   while IFS=$'\t' read n s; do grep -qE "^($s)" clases.txt && echo "$n"; done < firmas_codigo.tsv
   ```

Comprobación: salen los rastreadores que lleva la app, o nada si no lleva ninguno. Así fue como se comprobó que el APK de Rethink de Play lleva Google CrashLytics y el de GitHub no.

### 4.8 Sacar los registros al ordenador

Forma avanzada.

Para qué sirve: mirar los registros de todas las apps a la vez y cruzarlos con la lista de Exodus.
Tiempo: 10 minutos.

1. Se conecta el teléfono por ADB con la depuración inalámbrica de las opciones de desarrollador. Se empareja una vez y luego se conecta, con los puertos que enseña el teléfono.

   ```bash
   adb pair IP_DEL_TELEFONO:PUERTO_DE_EMPAREJAMIENTO
   adb connect IP_DEL_TELEFONO:PUERTO
   ```

2. En Rethink se hace una copia de seguridad en Descargas, en Configurar, Ajustes, Copia de seguridad y restauración, Respaldo.

3. Se pasa al ordenador y se borra del teléfono.

   ```bash
   mkdir -p ~/rethink_listas/telemetria && cd ~/rethink_listas/telemetria
   adb pull /sdcard/Download/Rethink_v0.5.8*.rbk copia.rbk
   adb shell rm /sdcard/Download/Rethink_v0.5.8*.rbk
   python3 -I -m zipfile -e copia.rbk rbk
   ```

4. Se sacan los dominios a los que más pregunta cada app y que no están bloqueados.

   ```bash
   sqlite3 -header -column rbk/rethink_logs.db "SELECT appName, queryStr, count(*) AS veces FROM DnsLogs WHERE isBlocked=0 GROUP BY appName, queryStr ORDER BY veces DESC LIMIT 50;"
   ```

5. Se cruzan con la lista de Exodus. El comando encuentra también los subdominios, por ejemplo `api2.amplitude.com` por `amplitude.com`.

   ```bash
   sqlite3 rbk/rethink_logs.db "SELECT DISTINCT queryStr FROM DnsLogs WHERE isBlocked=0" > vistos.txt
   awk 'NR==FNR{t[$1];next} {n=split($1,p,"."); for(i=1;i<n;i++){s=p[i]; for(j=i+1;j<=n;j++) s=s"."p[j]; if(s in t){print s"\t"$1; break}}}' ~/rethink_listas/fuentes/exodus_ok.txt vistos.txt
   ```

6. Se buscan los nombres típicos de telemetría.

   ```bash
   grep -iE '(^|[.-])(analytics|metrics?|telemetry|tracking|tracker|stats?|logs?|logging|crash(lytics|logs)?|beacon|sentry|events?)[.-]' vistos.txt
   ```

Comprobación: sale una lista de telemetría que todavía no se está bloqueando. Se bloquea desde la app como en el apartado 4.3, o se carga como lista propia con el apartado 6.9.

Para ver en directo por qué falla una app después de un bloqueo se usa el siguiente comando.

```bash
adb logcat -d | grep -E 'UnknownHostException|Unable to resolve host|Failed to connect to'
```

## 5. Tipos de amenazas y cómo protegerse

En este tema se explican dos tipos de amenazas de espionaje que afectan a un teléfono personal. De cada una se cuenta qué es, cómo llega al teléfono, cómo se puede notar y cómo protegerse, con qué indicadores se bloquea y la copia lista para importar en Rethink.

Un indicador es un dato que sirve para reconocer una amenaza, normalmente el dominio o la dirección IP del servidor al que manda los datos. Los investigadores los publican cuando descubren una campaña, y si se bloquean la amenaza ya no puede comunicarse aunque haya entrado en el teléfono.

### 5.1 Apps espía para vigilar a la pareja o a los hijos

Para qué sirve: entender qué es este tipo de app y dejar el teléfono protegido.
Tiempo: 10 minutos.
Qué hace falta: solo el teléfono.

Son apps que se venden por internet como control parental o para saber qué hace la pareja. Algunas de las más conocidas son mSpy, FlexiSPY, TheTruthSpy o Cocospy. En inglés se les llama stalkerware.

Una vez instaladas leen los mensajes, la ubicación, las fotos y las llamadas. A veces también graban el micrófono y lo mandan todo a un servidor desde donde la otra persona lo ve.

```mermaid
flowchart LR
    A["Alguien con el teléfono<br/>desbloqueado instala la app"] --> B["La app esconde su icono<br/>y recoge mensajes, fotos<br/>y ubicación"]
    B --> C["Intenta mandarlo<br/>a su servidor"]
    C --> R{"Rethink con los<br/>indicadores de Echap"}
    R -->|"Servidor en la lista"| X["Bloqueado, los datos<br/>no salen del teléfono"]
    R -->|"Servidor nuevo"| Y["Sale, por eso también<br/>hay que revisar el teléfono"]
```

Casi siempre llegan porque alguien las instala a mano, y para eso le basta con tener el teléfono desbloqueado unos minutos. Luego esconden el icono y se quedan funcionando por detrás.

Estas son las señales que pueden hacer sospechar.

- La batería dura menos de lo normal.
- El teléfono gasta más datos.
- Hay una app que no se conoce activada en Accesibilidad o en Administradores del dispositivo.
- Google Play Protect está apagado sin haberlo tocado.
- La otra persona sabe cosas que solo estaban en el teléfono.

Para protegerse se hace lo siguiente.

1. Se pone un bloqueo de pantalla con un PIN largo y no se deja el teléfono desbloqueado a nadie.
2. Se mira que Google Play Protect esté activado, en la app de Play Store, menú de la cuenta, Play Protect.
3. En Rethink se activa la regla Bloquear por defecto las aplicaciones recién instaladas, del apartado 3.2. Así, si alguien instala algo, no puede mandar nada hasta que se le dé permiso, y Rethink avisa.
4. Se revisan las tres pantallas del apartado 7.2, Accesibilidad, Acceso a notificaciones y Administradores del dispositivo.
5. Se cargan los indicadores de estas apps, como se explica a continuación.

Los indicadores los publica el colectivo Echap, que sigue más de 150 familias de estas apps. Son los dominios y las direcciones de los servidores a los que mandan los datos, así que aunque la app esté instalada no puede enviar lo que recoge.

También publican los nombres de paquete de las apps, que sirven para buscarlas con ADB como se explica en el apartado 7.2.

Para cargarlos hay dos formas. La sencilla es importar la copia `RethinkDNS_IOC_stalkerware_<fecha>_v0.5.8-GitHub.rbk` de la carpeta [`importar/`](importar/), como se explica en el apartado 5.3. La completa es sacar la lista actualizada con el apartado 6.2 y cargarla con el 6.9.

Comprobación: desde el navegador se intenta abrir `copy9.com`, que es la web de una de estas apps y está en la lista. No tiene que cargar.

![](docs/img/prueba-bloqueo.png)

Si se encuentra una app de este tipo lo recomendable es pensarlo bien antes de borrarla. Al quitarla la persona que la puso se entera y en una situación de violencia eso puede ser peligroso.

En España se puede llamar al 016, que es gratis y no sale en la factura. La Coalition Against Stalkerware tiene más información en `stopstalkerware.org`.

### 5.2 Spyware mercenario, Pegasus, Predator y parecidos

Para qué sirve: entender qué es este spyware y bajar el riesgo todo lo posible.
Tiempo: 10 minutos.
Qué hace falta: solo el teléfono.

Son programas espía muy avanzados que empresas privadas venden a gobiernos. Los más conocidos son Pegasus de NSO Group y Predator de Intellexa. Se han encontrado en teléfonos de periodistas, activistas, abogados y políticos.

Se hacen con el control completo del teléfono, incluidos los mensajes cifrados, porque los leen antes de que se cifren.

```mermaid
flowchart LR
    A["Enlace por SMS o<br/>ataque sin clic"] --> B["Aprovecha un fallo<br/>de seguridad"]
    B --> C["Se instala en memoria"]
    C --> D["Habla con su servidor"]
    U["Actualizar"] -.->|"cierra el fallo"| B
    N["No abrir enlaces raros"] -.->|"evita la entrada"| A
    RE["Reiniciar a diario"] -.->|"muchas veces lo borra"| C
    RT["Rethink con MVT"] -.->|"corta servidores conocidos"| D
```

Llegan por un enlace en un SMS o en un mensaje que solo hay que abrir, o incluso sin hacer nada, aprovechando fallos de seguridad que todavía no están arreglados. A esto último se le llama ataque sin clic.

Casi nunca se notan. Están hechos para no dejar rastro y solo se descubren con un análisis forense del teléfono.

Para protegerse se hace lo siguiente.

1. Se instalan las actualizaciones de Android y de las apps en cuanto salen. Es lo que más protege, porque cierra los fallos por los que entran.
2. Se reinicia el teléfono todos los días. Muchas de estas infecciones no aguantan un reinicio y tienen que volver a entrar.
3. No se abren enlaces que lleguen por SMS o por mensajería de gente que no se conoce, y menos si meten prisa.
4. Si el teléfono la tiene, se activa la Protección avanzada de Android, en Ajustes, Seguridad y privacidad.
5. Se cargan los indicadores de spyware mercenario, como se explica a continuación.

Los indicadores salen de las investigaciones de Amnistía Internacional, Citizen Lab y otros laboratorios, que analizan teléfonos de víctimas reales y publican los dominios y las direcciones que se usaban.

El proyecto MVT los junta en un índice con 18 campañas. Si se bloquean, una infección que use servidores ya conocidos no se puede comunicar.

Para cargarlos se importa la copia `RethinkDNS_IOC_spyware-mercenario_<fecha>_v0.5.8-GitHub.rbk` de la carpeta [`importar/`](importar/) con el apartado 5.3, o se saca la lista actualizada con el apartado 6.1.

Comprobación: en Configurar, Cortafuegos, Reglas de IP y puerto, Reglas de dominio salen miles de reglas bloqueadas.

![](docs/img/reglas-dominio.png)

Hay que tener en cuenta que estas empresas cambian de servidores todo el tiempo y los indicadores públicos solo tienen lo que ya se ha descubierto. Las listas protegen contra campañas conocidas pero no contra las nuevas, por eso es importante actualizar y reiniciar a diario.

Si alguien cree que puede ser objetivo de verdad, la Digital Security Helpline de Access Now y el Security Lab de Amnistía Internacional analizan teléfonos gratis.

### 5.3 Importar una copia lista

Para qué sirve: cargar los indicadores sin necesidad de ordenador.
Tiempo: 5 minutos.
Qué hace falta: el teléfono con la versión de GitHub recién instalada.

En la carpeta [`importar/`](importar/) del repositorio hay tres copias de Rethink listas para restaurar. Se generaron en una instalación limpia, solo con fuentes públicas, y se comprobó que se restauran correctamente.

| Archivo | Qué lleva |
|---------|-----------|
| `RethinkDNS_IOC_stalkerware_…` | Apps espía de pareja o hijos |
| `RethinkDNS_IOC_spyware-mercenario_…` | Pegasus, Predator y 16 campañas más |
| `RethinkDNS_IOC_todo_…` | Las dos anteriores y servidores de botnets |

1. Se descarga en el teléfono el archivo que se quiera de la carpeta `importar/`.
2. Se entra en Configurar, Ajustes, Copia de seguridad y restauración, Restaurar.
3. Se elige el archivo descargado. La app se reinicia sola.
4. Se vuelve a hacer la configuración básica del tema 2, porque la copia viene con los valores de fábrica.

Comprobación: en Configurar, Cortafuegos, Reglas de IP y puerto salen las reglas cargadas.

![](docs/img/reglas-dominio.png)

Antes de restaurar hay que tener en cuenta tres cosas.

- Restaurar cambia toda la configuración de Rethink. Lo recomendable es hacerlo nada más instalar o hacer antes una copia propia.
- Las copias se probaron con la versión de GitHub 0.5.8, y la propia app avisa de que una copia no funciona entre versiones distintas.
- Llevan los indicadores del día en que se hicieron. Lo recomendable es repetir el proceso cada pocos meses con el tema 6.

En la carpeta está también el archivo `SHA256SUMS`, con la huella de cada copia para comprobar que nadie la ha cambiado.

## 6. Listas de indicadores: de dónde salen y cómo se preparan

Forma avanzada.

En este tema se explica de dónde sale cada lista, cómo se descarga actualizada y cómo se cargan todas en Rethink de una vez.

### Catálogo de listas

| N.º | Lista | Qué bloquea | Fuente | Tamaño (29-11-2026) | En `listas/` |
|----|-------|-------------|--------|---------------------|--------------|
| 6.1 | Spyware mercenario | Pegasus, Predator, Candiru y 15 campañas más | MVT | 4.973 dominios, 65 IP | Sí |
| 6.2 | Stalkerware | Apps para espiar a parejas o hijos | Echap | 962 dominios, 53 IP | Sí |
| 6.3 | Telemetría de fabricantes | Lo que manda el sistema del teléfono | HaGeZi | Entre 147 y 535 por fabricante | No |
| 6.4 | Rastreadores en apps | Publicidad y medición dentro de las apps | Exodus Privacy | 578 dominios | No |
| 6.5 | Redes criminales | Rangos de red de grupos criminales | Spamhaus DROP | 1.816 rangos | No, por licencia |
| 6.6 | Botnets | Servidores de control activos | Feodo Tracker | 5 IP | Sí |
| 6.7 | Fuentes descartadas | URLhaus, ThreatFox, HaGeZi TIF | | | |

Quien no quiera generar nada tiene ya hechas las listas que se pueden compartir en la carpeta `listas/` del repositorio. De dónde sale cada una y su licencia está en [FUENTES.md](FUENTES.md).

### 6.0 Preparación del ordenador

Para qué sirve: tener las herramientas y una carpeta de trabajo.
Tiempo: 5 minutos.

1. En Debian o Ubuntu se instala lo necesario con la siguiente combinación de comandos.

   ```bash
   sudo apt install curl jq sqlite3 python3 adb default-jre-headless
   ```

2. Se crea una carpeta nueva y vacía y se preparan dos filtros, uno para dominios y otro para direcciones IP.

   ```bash
   mkdir -p ~/rethink_listas/fuentes && cd ~/rethink_listas/fuentes
   DOM='^([a-z0-9_]([a-z0-9_-]{0,61}[a-z0-9])?\.)+[a-z]{2,}$'
   IP4='^([0-9]{1,3}\.){3}[0-9]{1,3}(/[0-9]{1,2})?$'
   ```

Los filtros sirven para quedarse solo con lo que tiene forma de dominio o de IP. Se trabaja en una carpeta aparte porque lo que se descarga son datos de otros, y todos los apartados de este tema se hacen en la misma terminal.

### 6.1 Spyware mercenario

Para qué sirve: sacar los dominios y las IP de Pegasus, Predator, Candiru y el resto.
Tiempo: 3 minutos.

El proyecto MVT de Amnistía Internacional tiene un índice llamado `indicators.yaml` con la ubicación de un archivo STIX2 por cada campaña investigada. STIX2 es un formato estándar para compartir indicadores. Los autores son Amnistía, Citizen Lab, Kaspersky, Google, Meta, Cisco Talos, Lookout, iVerify y otros.

1. Se descarga el índice y se saca la dirección de cada campaña, menos la de stalkerware, que va en el apartado 6.2.

   ```bash
   curl -sfL -o indicators.yaml https://raw.githubusercontent.com/mvt-project/mvt-indicators/main/indicators.yaml
   awk '/^  -/{n=""} /name:/{sub(/^ *name: */,"");n=$0} /owner:/{o=$2} /repo:/{r=$2} /branch:/{b=$2} /path:/{print n"\thttps://raw.githubusercontent.com/"o"/"r"/"b"/"$2}' indicators.yaml | grep -v '^Stalkerware' > urls.tsv
   ```

2. Se descarga cada campaña.

   ```bash
   mkdir -p stix
   while IFS=$'\t' read n u; do curl -sfL -o "stix/$(basename "$u")" "$u" || echo "FALLA $u"; done < urls.tsv
   ```

3. Se sacan los dominios, las IP y los nombres de paquete.

   ```bash
   jq -r '.objects[]?|select(.type=="indicator")|.pattern' stix/*.stix2 > patrones.txt
   grep -oP "domain-name:value\s*=\s*'\K[^']+" patrones.txt | tr 'A-Z' 'a-z' | sed 's/\.$//' | grep -E "$DOM" | sort -u > mercenario_dominios.txt
   grep -oP "ipv4-addr:value\s*=\s*'\K[^']+" patrones.txt | grep -E "$IP4" | sort -u > mercenario_ips.txt
   grep -oP "app:id\s*=\s*'\K[^']+" patrones.txt | sort -u > mercenario_paquetes.txt
   wc -l mercenario_*.txt
   ```

Comprobación: salen tres archivos, uno con varios miles de dominios y otros dos con unas decenas de IP y de paquetes.

<details>
<summary>Más detalle</summary>

En la fecha de este manual el índice tiene 18 campañas además de la de stalkerware.

NSO Group Pegasus, Intellexa Predator, RCS Lab, una campaña de una empresa de spyware mercenario que documentó Amnistía en 2023, Quadream KingSpawn, Operation Triangulation, WyrmSpy y DragonEgg, Wintego Helios, NoviSpy, EagleMsgSpy, Candiru DevilsTongue, ResidentBat, Cellebrite, DarkSword, Coruna, Morpheus, BTMOB y Spyrtacus.

Cada STIX trae indicadores de muchos tipos, como huellas de archivos, nombres de procesos, correos, certificados o rutas. Rethink solo puede usar los dominios y las IP. Los nombres de paquete se guardan para el apartado 7.2.

</details>

### 6.2 Stalkerware, apps de vigilancia de pareja o hijos

Para qué sirve: sacar los dominios, las IP y los paquetes de apps como mSpy, FlexiSPY o TheTruthSpy.
Tiempo: 2 minutos.

1. Se descargan el CSV de red y el YAML de apps del repositorio de Echap.

   ```bash
   curl -sfL -o network.csv https://raw.githubusercontent.com/AssoEchap/stalkerware-indicators/master/generated/network.csv
   curl -sfL -o ioc.yaml https://raw.githubusercontent.com/AssoEchap/stalkerware-indicators/master/ioc.yaml
   ```

2. Se sacan los dominios, las IP y los paquetes.

   ```bash
   awk -F, 'NR>1 && $1=="domain"{print tolower($2)}' network.csv | sed 's/\.$//' | grep -E "$DOM" | sort -u > stalkerware_dominios.txt
   awk -F, 'NR>1 && $1=="ipv4"{print $2}' network.csv | grep -E "$IP4" | sort -u > stalkerware_ips.txt
   awk '/^  packages:/{p=1;next} /^  [a-z_]+:/{p=0} p && /^  - /{print $2}' ioc.yaml | sort -u > stalkerware_paquetes.txt
   wc -l stalkerware_*.txt
   ```

Comprobación: salen unos mil dominios, unas decenas de IP y unos seiscientos paquetes.

### 6.3 Telemetría de fabricantes

Para qué sirve: sacar la lista del fabricante del teléfono sin lo que puede romper las notificaciones o las actualizaciones.
Tiempo: 2 minutos.

1. Se elige el fabricante y se descarga su lista. Puede ser `samsung`, `xiaomi`, `huawei`, `oppo-realme` o `vivo` y en el ejemplo se usa Samsung.

   ```bash
   FAB=samsung
   curl -sfL -o fabricante.txt https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/native.$FAB-onlydomains.txt
   ```

2. Se apartan los dominios que pueden romper algo.

   ```bash
   grep -v '^#' fabricante.txt | grep -iE 'push|ota|cota|update|account|auth|login|find' > fabricante_revisar.txt
   grep -v '^#' fabricante.txt | grep -viE 'push|ota|cota|update|account|auth|login|find' | grep -E "$DOM" | sort -u > fabricante_ok.txt
   wc -l fabricante_ok.txt fabricante_revisar.txt
   ```

Comprobación: en `fabricante_ok.txt` quedan casi todos los dominios. En `fabricante_revisar.txt` quedan los dudosos, que se pueden ir añadiendo después de uno en uno con el método del apartado 4.3.

### 6.4 Rastreadores en apps

Para qué sirve: sacar los dominios de los 432 rastreadores que conoce Exodus Privacy.
Tiempo: 2 minutos.

1. Se descarga la base de datos de rastreadores y se sacan sus dominios.

   ```bash
   curl -sfL -o trackers.json https://reports.exodus-privacy.eu.org/api/trackers
   jq -r '.trackers[].network_signature' trackers.json | tr '|' '\n' | sed -e 's/\\//g' -e 's/^\^//' -e 's/\$$//' -e 's/^\.//' | tr 'A-Z' 'a-z' | grep -E "$DOM" | sort -u > exodus_dominios.txt
   ```

2. Se quitan los dominios que rompen el inicio de sesión, las notificaciones o los mapas, usando la lista de exclusiones del repositorio.

   ```bash
   grep -v '^#' ~/rethink-guia/listas/excluir_rompen.txt > excluir.txt
   grep -vxFf excluir.txt exodus_dominios.txt > exodus_ok.txt
   wc -l exodus_ok.txt
   ```

Comprobación: salen unos 578 dominios.

<details>
<summary>Más detalle</summary>

Al revisar la lista completa se ve que algunas firmas cogen demasiado. Las de Facebook incluyen `facebook.com` entero y la de Google Ads incluye `google.com`.

También salen el inicio de sesión de Microsoft, las notificaciones de OneSignal, los mapas de Mapbox, los GIF de Giphy, los enlaces de Branch y el inicio de sesión de Gigya, que usan muchas apps de bancos y de tiendas. Por eso se quitan.

Quien no use Facebook ni entre con Facebook en ninguna app puede borrar `facebook.com` de `excluir.txt` para bloquearlo.

</details>

### 6.5 Redes criminales

Para qué sirve: sacar los rangos de red que tienen secuestrados o alquilados grupos criminales.
Tiempo: 1 minuto.

Las condiciones de Spamhaus no dejan compartir la lista, así que cada uno la descarga con la siguiente combinación de comandos.

```bash
curl -sfL -o drop_v4.json https://www.spamhaus.org/drop/drop_v4.json
curl -sfL -o drop_v6.json https://www.spamhaus.org/drop/drop_v6.json
jq -r 'select(.cidr)|.cidr' drop_v4.json drop_v6.json | sort -u > spamhaus_rangos.txt
wc -l spamhaus_rangos.txt
```

Comprobación: salen unos 1.800 rangos IPv4 e IPv6.

### 6.6 Botnets

Para qué sirve: sacar las IP de los servidores que controlan redes de equipos infectados.
Tiempo: 1 minuto.

```bash
curl -sfL -o feodo.txt https://feodotracker.abuse.ch/downloads/ipblocklist.txt
grep -v '^#' feodo.txt | grep -E "$IP4" | sort -u > feodo_ips.txt
```

Comprobación: sale un archivo con pocas IP. Es normal porque la lista solo tiene los servidores que están activos en ese momento.

### 6.7 Fuentes descartadas

Estas fuentes se revisaron y al final no se usan.

URLhaus y ThreatFox, de abuse.ch, ya no dejan descargar los dominios, dan el error 410 y ahora piden una clave.

HaGeZi TIF tiene 172.000 dominios en su versión más pequeña. Son demasiados para meterlos como reglas propias y las listas del apartado 3.1 ya cubren algo parecido.

### 6.8 Limpieza de las IP

Para qué sirve: quitar de las listas las IP que no se deben bloquear.
Tiempo: 2 minutos.

Al revisar las IP de spyware mercenario y de stalkerware se ve que algunas son de Google y de Cloudflare, en este manual salieron 8 en la de mercenario y 12 en la de stalkerware.

Son direcciones que comparten miles de webs y servicios y si se bloquean se rompen páginas y apps que no tienen nada que ver.

1. Se descargan los rangos de las principales redes de distribución de contenidos.

   ```bash
   curl -sfL -o cf4.txt https://www.cloudflare.com/ips-v4
   curl -sfL -o goog.json https://www.gstatic.com/ipranges/goog.json
   curl -sfL -o aws.json https://ip-ranges.amazonaws.com/ip-ranges.json
   curl -sfL -o fastly.json https://api.fastly.com/public-ip-list
   ```

2. Se quitan de las listas las IP privadas y las que caen dentro de esos rangos.

   ```bash
   python3 -I - <<'EOF'
   import ipaddress, json
   nets  = [ipaddress.ip_network(l.strip()) for l in open('cf4.txt') if l.strip()]
   nets += [ipaddress.ip_network(p['ipv4Prefix']) for p in json.load(open('goog.json'))['prefixes'] if 'ipv4Prefix' in p]
   nets += [ipaddress.ip_network(p['ip_prefix']) for p in json.load(open('aws.json'))['prefixes'] if p['service'] == 'CLOUDFRONT']
   nets += [ipaddress.ip_network(p) for p in json.load(open('fastly.json'))['addresses']]
   for f in ['mercenario_ips.txt', 'stalkerware_ips.txt', 'feodo_ips.txt']:
       ok, quitadas = [], []
       for l in open(f):
           ip = ipaddress.ip_network(l.strip(), strict=False)
           malo = ip.is_private or any(ip.subnet_of(n) for n in nets if n.version == ip.version)
           (quitadas if malo else ok).append(l.strip())
       open(f, 'w').write('\n'.join(ok) + '\n')
       print(f, len(ok), 'quitadas:', quitadas)
   EOF
   ```

Comprobación: el comando dice cuántas IP quedan en cada lista y cuáles se han quitado.

### 6.9 Carga de las listas en Rethink

Para qué sirve: meter en Rethink todas las listas elegidas de una sola vez.
Tiempo: 15 minutos.

La app no deja importar miles de reglas desde la pantalla, así que se cargan editando su copia de seguridad. El archivo `.rbk` es un ZIP que lleva dentro la base de datos de la app.

```mermaid
flowchart LR
    A["Teléfono<br/>hacer copia .rbk"] -->|"adb pull"| B["Ordenador<br/>descomprimir"]
    B --> C["Meter las listas<br/>en bravedns.db"]
    C --> D["Volver a comprimir"]
    D -->|"adb push"| E["Teléfono<br/>restaurar la copia"]
```

1. En Rethink se hace una copia de seguridad en Descargas, en Configurar, Ajustes, Copia de seguridad y restauración, Respaldo.

2. Se pasa al ordenador, se borra del teléfono y se descomprime.

   ```bash
   mkdir -p ~/rethink_listas/trabajo && cd ~/rethink_listas/trabajo
   adb pull /sdcard/Download/Rethink_v0.5.8*.rbk original.rbk
   adb shell rm /sdcard/Download/Rethink_v0.5.8*.rbk
   mkdir rbk && cd rbk && python3 -I -m zipfile -e ../original.rbk . && ls
   ```

   Tienen que salir `bravedns.db`, `rethink_logs.db`, `rethink_backup.txt` y `shared_prefs_backup.txt`.

3. Se juntan las listas que se quieran usar. Las que no interesen se quitan del comando.

   ```bash
   cd ~/rethink_listas/trabajo
   F=~/rethink_listas/fuentes
   cat $F/mercenario_dominios.txt $F/stalkerware_dominios.txt $F/exodus_ok.txt $F/fabricante_ok.txt | grep -v '^#' | sort -u > dominios.txt
   cat $F/mercenario_ips.txt $F/stalkerware_ips.txt $F/feodo_ips.txt $F/spamhaus_rangos.txt | grep -v '^#' | sort -u > ips.txt
   wc -l dominios.txt ips.txt
   ```

4. Se preparan las reglas. De cada dominio se hace una regla exacta y otra con comodín.

   ```bash
   TS=$(date +%s%3N)
   { echo "BEGIN;"
     while read d; do
       echo "INSERT OR IGNORE INTO CustomDomain VALUES('$d',-1000,'',1,0,$TS,0,1,'','');"
       echo "INSERT OR IGNORE INTO CustomDomain VALUES('*.$d',-1000,'',1,1,$TS,0,1,'','');"
     done < dominios.txt
     echo "COMMIT;"; } > dominios.sql
   awk -v ts=$TS 'BEGIN{print "BEGIN;"} {print "INSERT OR IGNORE INTO CustomIp VALUES(-1000,\x27"$1"\x27,0,\x27\x27,1,1,0,0,"ts",\x27\x27,\x27\x27);"} END{print "COMMIT;"}' ips.txt > ips.sql
   ```

5. Se meten en la base de datos y se comprueba que ha quedado bien.

   ```bash
   cd rbk
   sqlite3 bravedns.db < ../dominios.sql
   sqlite3 bravedns.db < ../ips.sql
   sqlite3 bravedns.db "SELECT count(*) FROM CustomDomain; SELECT count(*) FROM CustomIp; PRAGMA integrity_check;"
   ```

   La última línea tiene que decir `ok`.

6. Se vuelve a comprimir y se pasa al teléfono.

   ```bash
   python3 -I -m zipfile -c ../Rethink_listas.rbk shared_prefs_backup.txt bravedns.db rethink_logs.db rethink_backup.txt
   cd .. && adb push Rethink_listas.rbk /sdcard/Download/
   ```

7. En Rethink se restaura en Configurar, Ajustes, Copia de seguridad y restauración, Restaurar, eligiendo `Rethink_listas.rbk`. La app se reinicia sola.

8. Se borra el archivo del teléfono.

   ```bash
   adb shell rm /sdcard/Download/Rethink_listas.rbk
   ```

Comprobación: en Configurar, Cortafuegos, Reglas de IP y puerto salen miles de reglas de dominio y de IP bloqueadas.

![](docs/img/reglas-ip.png)

<details>
<summary>Más detalle</summary>

Las reglas de dominio se guardan en la tabla `CustomDomain`. Se usa `uid` -1000 para que valgan para todas las apps, `status` 1 para bloquear, y `type` 0 para un dominio exacto o 1 para un comodín. El comodín `*.ejemplo.com` no incluye `ejemplo.com` y por eso se hacen las dos.

Las reglas de IP se guardan en la tabla `CustomIp`, con `uid` -1000, `status` 1 y el puerto a 0 para que valga para todos. Admite direcciones sueltas y rangos.

Con `INSERT OR IGNORE` se respetan las reglas que ya hubiera, así que si había alguna de confianza no se pisa.

La copia se hace y se restaura con la misma versión de la app, porque `rethink_backup.txt` guarda el número de versión.

</details>

Si algo falla:
- La app no acepta la copia: se hizo con otra versión, se repite desde el paso 1.
- Deja de funcionar una app: se busca la regla culpable en el registro DNS como en el apartado 4.3 y se borra, o se le pone a esa app Omisión global.

## 7. Comprobación y búsqueda de apps espía

### 7.1 Comprobar que el bloqueo funciona

Para qué sirve: confirmar que las reglas están haciendo su trabajo.
Tiempo: 2 minutos.

1. Desde el navegador se intenta abrir `copy9.com`, la web de una app espía que está en la lista de stalkerware. No tiene que cargar.

   ![](docs/img/prueba-bloqueo.png)

2. En Configurar, Registros, DNS se busca `copy9`. La consulta sale bloqueada con respuesta `0.0.0.0`.

   ![](docs/img/registro-dns-bloqueo.png)

3. Se usa el teléfono un día normal, con el banco, la mensajería, los mapas, las compras y el correo.

Comprobación: la web no carga, el registro la marca como bloqueada y el resto de apps funciona correctamente.

### 7.2 Buscar apps espía instaladas

Para qué sirve: comprobar que no hay ninguna app espía en el teléfono.
Tiempo: 5 minutos.

De forma básica se revisan las tres pantallas por las que entran casi todas estas apps. Solo tienen que salir apps que se conozcan.

1. Ajustes, Accesibilidad, Aplicaciones descargadas o Servicios descargados.
2. Ajustes, Aplicaciones, Acceso especial, Acceso a notificaciones.
3. Ajustes, Seguridad, Administradores de dispositivos o Apps de administración del dispositivo.

![](docs/img/accesibilidad.png)

De forma avanzada, con ADB, se compara la lista de apps instaladas con las listas de paquetes de los apartados 6.1 y 6.2 con la siguiente combinación de comandos.

```bash
adb shell pm list packages | sed 's/^package://' | sort > instaladas.txt
cat ~/rethink_listas/fuentes/stalkerware_paquetes.txt ~/rethink_listas/fuentes/mercenario_paquetes.txt | grep -v '^#' | sort -u > espia.txt
comm -12 espia.txt instaladas.txt
adb shell settings get secure enabled_accessibility_services
adb shell settings get secure enabled_notification_listeners
adb shell dumpsys device_policy | grep -iE 'admin|package'
```

Comprobación: `comm` no saca nada y en las otras tres solo salen apps conocidas.

Si se encuentra algo o se sospecha de una infección de verdad, lo recomendable es pedir ayuda a la Digital Security Helpline de Access Now o al Security Lab de Amnistía Internacional, que pueden analizar el teléfono con MVT.

## 8. Consumo con la app siempre encendida

Para qué sirve: saber cuánto gasta Rethink funcionando las 24 horas.

En el teléfono de las pruebas Rethink lleva un par de meses encendido todo el tiempo, con las reglas del tema 6 cargadas y un uso normal con mensajería, navegador, vídeo, música y llamadas. En el día a día no se nota en la batería.

Para ponerle números se miraron las estadísticas del propio Android en dos momentos.

En una medición de 7 horas desde la última carga y con 3 horas de pantalla encendida, Rethink gastó 34,4 mAh, unos 4,8 mAh por hora. Es el 2,1 % de todo lo que gastó el teléfono en ese tiempo, y el 3,3 % si se saca la pantalla de la cuenta.

Haciendo la cuenta para un día entero salen unos 116 mAh, menos del 3 % de la batería.

Por otro lado, el proceso de Rethink llevaba 9 días y 11 horas sin pararse y en ese tiempo había usado 1 hora y 18 minutos de procesador. Son unos 20 segundos por hora, más o menos el 0,6 % de un solo núcleo.

La pantalla de batería del fabricante da una cifra más alta, un 8,38 %, porque hace su propia cuenta y no explica cómo. No se consiguió llegar a ese número con los datos de Android, así que se dan las dos.

<details>
<summary>Más detalle</summary>

La mayor parte de lo que gasta Rethink es la radio móvil, 20,4 mAh de los 34,4. Pasa porque todas las consultas DNS del teléfono salen cifradas desde Rethink hacia Quad9, y Android le apunta a Rethink el uso de la radio de esas consultas. El procesador son otros 10,9 mAh.

Si se activan las listas en el dispositivo del apartado 3.1 sube algo la memoria, porque las listas se cargan en el teléfono.

Para repetir la medición en otro teléfono se usa la siguiente combinación de comandos justo antes de ponerlo a cargar.

```bash
U=$(adb shell cmd package list packages -U com.celzero.bravedns | grep -oE 'uid:[0-9]+' | cut -d: -f2)
adb shell dumpsys batterystats > batterystats.txt
grep -m1 "Time on battery:" batterystats.txt
grep -m1 "actual drain" batterystats.txt
grep "UID u0a$((U-10000)):" batterystats.txt | head -1
adb shell "ps -A -o RSS,TIME,ELAPSED,NAME | grep celzero"
```

La primera línea de `grep` da el tiempo con batería, la segunda lo que ha gastado el teléfono entero y la tercera lo que ha gastado Rethink. El último comando da el tiempo de procesador que lleva el proceso y cuánto tiempo lleva encendido.

</details>

## 9. Antes de compartir una copia

Forma avanzada.

Para qué sirve: quitar los datos personales de una copia de Rethink antes de pasársela a otra persona.
Tiempo: 5 minutos.

Una copia de Rethink guarda muchas más cosas que las reglas. Lleva las apps que se tienen instaladas, los registros de todo lo que se ha visitado, las claves de WireGuard y las reglas de confianza, que dicen qué servicios se usan.

1. Se descomprime la copia como en el paso 2 del apartado 6.9.

2. Se borran las tablas que tienen datos personales.

   ```bash
   sqlite3 bravedns.db "DELETE FROM AppInfo; DELETE FROM ProxyApplicationMapping; DELETE FROM WgConfigFiles; DELETE FROM CustomDomain WHERE uid<>-1000 OR status<>1; DELETE FROM CustomIp WHERE uid<>-1000 OR status<>1; VACUUM;"
   sqlite3 rethink_logs.db "DELETE FROM DnsLogs; DELETE FROM ConnectionTracker; DELETE FROM RethinkLog; DELETE FROM IpInfo; DELETE FROM Events; VACUUM;"
   ```

3. Se cambia `shared_prefs_backup.txt` por el de una copia hecha en una instalación limpia de la misma versión.

4. Se comprueba qué tablas siguen teniendo datos.

   ```bash
   for t in $(sqlite3 bravedns.db .tables); do n=$(sqlite3 bravedns.db "SELECT count(*) FROM $t"); [ "$n" != 0 ] && echo "$t $n"; done
   ```

5. Se vuelve a comprimir como en el paso 6 del apartado 6.9.

Comprobación: ya no salen `AppInfo`, `ProxyApplicationMapping` ni `WgConfigFiles`. Lo que queda son las reglas generales y los servidores DNS que trae la app de fábrica.

<details>
<summary>Más detalle</summary>

`AppInfo` y `ProxyApplicationMapping` guardan la lista de apps instaladas con su nombre y su paquete. `WgConfigFiles` guarda las configuraciones de WireGuard con sus claves privadas.

Las reglas con `uid` distinto de -1000 son de una app concreta y las de `status` 2 son de confianza, y las dos dicen qué apps y qué servicios se usan. `rethink_logs.db` tiene todos los registros de DNS y de conexiones.

`shared_prefs_backup.txt` guarda los ajustes de la app, con fechas de instalación y un identificador de la instalación.

Las listas propias también dicen cosas. Una lista de telemetría hecha con el método del tema 4 dice qué apps y qué marca de teléfono se usan, y una lista de exclusiones dice qué apps se rompían. Lo que se comparte en público tiene que salir solo de fuentes públicas.

</details>

## 10. Bibliografía

- https://github.com/celzero/rethink-app
- https://rethinkdns.com
- https://github.com/mvt-project/mvt-indicators
- https://github.com/AmnestyTech/investigations
- https://github.com/AssoEchap/stalkerware-indicators
- https://github.com/hagezi/dns-blocklists
- https://reports.exodus-privacy.eu.org
- https://www.spamhaus.org/blocklists/do-not-route-or-peer/
- https://feodotracker.abuse.ch/blocklist/
- https://stopstalkerware.org
- https://quad9.net
- https://dontkillmyapp.com
- https://developer.android.com/tools/adb

## Anexo A: Batería según el fabricante

Para qué sirve: que el sistema no cierre Rethink en segundo plano.

Cada fabricante lo llama de una manera. Estas son las rutas más habituales, y si no coinciden con el teléfono la web dontkillmyapp.com tiene instrucciones para cada marca.

1. Android puro y Pixel: Ajustes, Aplicaciones, RethinkDNS, Uso de batería de la aplicación, Sin restricciones.
2. Samsung: Ajustes, Aplicaciones, RethinkDNS, Batería, Sin restricciones. Además se quita de Aplicaciones en suspensión y de Aplicaciones en suspensión profunda, en Ajustes, Batería, Límites de uso en segundo plano.
3. Xiaomi, Redmi y POCO: Ajustes, Aplicaciones, Administrar aplicaciones, RethinkDNS, Ahorro de batería, Sin restricciones. En la misma ficha se activa Inicio automático.
4. Huawei y Honor: Ajustes, Batería, Inicio de aplicaciones, RethinkDNS, Gestionar manualmente, con las tres opciones activadas.
5. Oppo, Realme y OnePlus: Ajustes, Aplicaciones, RethinkDNS, Uso de batería, Permitir actividad en segundo plano y Permitir inicio automático.

Algunos fabricantes tienen además su propio gestor, que cierra apps en segundo plano o cuando se limpian las apps recientes. Pasa en Xiaomi, Oppo, Vivo, Huawei y también en Samsung. En esos teléfonos se hace también lo siguiente.

1. Se activa el inicio automático de Rethink desde los ajustes del teléfono. Tiene que ser desde la pantalla del sistema, porque en algunos fabricantes cambiarlo por ADB no hace nada.
2. Se abre la vista de apps recientes, se deja pulsada la tarjeta de RethinkDNS y se bloquea con el candado, para que no se cierre al borrar todo.
3. Después de cada reinicio se abre Rethink y se mira que pone PROTEGIDO, por lo menos las primeras veces.

Sin estos ajustes el sistema llegó a cortar durante las pruebas la descarga de las listas al 75 %. En otra ocasión Rethink no arrancó solo después de reiniciar y el teléfono se quedó sin protección sin avisar.

Comprobación: después de una noche con el teléfono bloqueado, por la mañana Rethink sigue poniendo PROTEGIDO.
