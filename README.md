# Manual RethinkDNS

En este repositorio se presenta un manual para configurar RethinkDNS en un teléfono Android sin necesidad de root. Se ha realizado después de usar Rethink a diario durante varios meses, ya que la mayoría de la información que se encuentra en internet se queda en la instalación y en activar algunas listas de bloqueo.

El manual se encuentra en [MANUAL.md](MANUAL.md). En él se explica la instalación desde GitHub y el motivo por el que no se recomienda la versión de Play. Seguidamente se explica la configuración básica y cómo revisar con quién se conecta cada aplicación para ir bloqueando lo que no hace falta. Finalmente se explica cómo protegerse del stalkerware y del spyware mercenario con indicadores públicos.

En la carpeta [`importar/`](importar/) se encuentran copias de Rethink preparadas para restaurar con las reglas ya cargadas, junto a su `SHA256SUMS` para comprobar que se han descargado correctamente. Las listas por tipo de amenaza están en [`listas/`](listas/) y el origen de cada una se indica en [FUENTES.md](FUENTES.md).

Hay que tener en cuenta que Rethink filtra a nivel de DNS y de conexión. Bloquea la comunicación con servidores conocidos pero no detecta ni elimina nada que ya esté instalado en el teléfono. Para eso son necesarias herramientas forenses como MVT.

Los indicadores públicos solo cubren la infraestructura que ya se ha descubierto. El spyware mercenario cambia de servidores con frecuencia, por lo que las listas sirven para las campañas conocidas pero no para las nuevas. Lo más importante sigue siendo mantener el teléfono actualizado.

Una aplicación que use su propio DNS cifrado o que se conecte directamente por IP puede saltarse las reglas de dominio. Para estos casos en el manual se explican las reglas globales del cortafuegos y el bloqueo por IP.

Todo se ha probado con RethinkDNS 0.5.8 de GitHub en Android 15 y en un emulador con Android 17. Las copias de `importar/` dependen de la versión de la aplicación, ya que Rethink no garantiza que una copia funcione correctamente entre versiones distintas.

RethinkDNS es una aplicación Open Source y gratuita con licencia Apache-2.0, desarrollada por Celzero. Su desarrollador principal es Mohammed Hussain, [@hussainmohd-a](https://github.com/hussainmohd-a), junto a [@ignoramous](https://github.com/ignoramous) y el resto de colaboradores del proyecto. La aplicación se debe instalar siempre desde su página oficial.

https://github.com/celzero/rethink-app/releases/latest

Gracias a su equipo por mantener esta herramienta. Este manual no tiene relación con sus desarrolladores.
