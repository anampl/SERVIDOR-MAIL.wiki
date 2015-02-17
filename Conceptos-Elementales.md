#1. Diferencia entre SMTP y POP, POP3, IMAP caracteristicas de cada uno, ventajas y desventajas, enlaces a paginas o videos de interes. 

**SMTP:** Es el protocolo estándar de Internet para el intercambio de correo electrónico y responde a las siglas de Protocolo Simple de Transmisión de Correo (Simple Mail Transfer Protocol).
Para ser un poco más claro, usted al momento de enviar un correo electrónico utiliza como medio un servidor SMTP que es el encargado de hacer llegar el correo a su destino, lo podemos comparar con el servicio postal, para hacer entrega del correo necesitamos de tres datos importantes el origen, el destino y el medio que es el servidor SMTP.

La autenticación SMTP se configura con el fin de elevar los niveles de seguridad y eficacia del servicio de correo electrónico y con el objetivo de minimizar la posibilidad que su cuenta sea utilizada sin autorización desde su PC o desde otras, asimismo disminuirá la posibilidad que su PC sea utilizada como "puente" para el envío de correos masivos a través de nuestros servidores.

**IMAP:** es la abreviatura de "Internet Message Access Protocol". IMAP le ofrece la posibilidad de administrar sus E-Mails directamente en el servidor de E-Mail, es decir, si elige el protocolo IMAP para establecer su cuenta de correo en su programa de E-Mail, los correos que reciba no se descargarán en su ordenador, sino que simplemente recibirá una lista de sus mensajes y sus correspondientes asuntos. Generalmente sólo aparecerán los encabezamientos de los E-Mails (esta opción también podrá modificarse en los respectivos programas de E-Mail). 
Además puede crear su propia carpeta en el servidor de E-Mail y desplazar ahí sus mensajes.Permite acceder a varios clientes al mismo buzón, facilitando el acceso posterior a los mensajes de correo disponibles en el servidor mediante correo web.

Al hacer doble clic sobre el encabezamiento elegido, el E-Mail correspondiente será mostrado en su totalidad. 

Para trasladar un E-Mail a su PC, basta con arrastrarlo hasta la bandeja de entrada local. Al borrar los E-Mails, éstos aparecerán como "eliminados", por ejemplo en Outlook, para que éstos se borren definitivamente del servidor, elija la opción "Editar/Borrar mensajes de forma permanente"

**Ventajas al utilizar IMAP:**

* Poder acceder a los E-Mails desde cualquier ordenador
* Poder compartir un buzón de correo con otros usuarios
* IMAP le permite crear carpetas y subcarpetas en el servidor de forma rápida y sencilla. Las carpetas creadas con      los programas de E-Mail se encontrarán en realidad en el servidor
* Se pueden llevar a cabo tareas como "buscar" o "clasificar" con ordenadores que no tengan mucha potencia, ya que la acción tiene lugar en el servidor y no en el PC local
* Además el servidor IMAP soporta extensiones IDLE, es decir, los nuevos E-Mails recibidos se mostrarán como no leidos en la bandeja de entrada y Ud. recibirá un aviso. No será por tanto necesario hacer clic en "recibir" ni establecer un Polling-Interval. 
Esta función está generalmente activada en los programas de E-Mail más comunes (por ejemplo Outlook, Outlook Express, Thunderbird, Netscape, etc).

**Desventajas al utilizar IMAP:**

Tenga en cuenta que para poder editar sus E-Mails es necesaria una conexión a Internet consistente. 

La recepción de E-Mails mediante el protocolo POP3 se lleva a cabo generalmente a través del puerto 110, mientras que para IMAP se utiliza el puerto 143. 
El envío de E-Mails mediante SMTP se lleva a cabo a través del puerto 25.

Los E-Mails son borrados de la bandeja de entrada(Inbox) tras aproximadamente 90 días. En algunos casos, dependiendo del servidor, se realiza el borrado con unos días de retraso.

Los E-Mails que se han movido a una carpeta propia o que no se encuentran en la bandeja de entrada, siguen guardados y no son borrados.


**POP, POP3:** La a expresión inglesa Post Office Protocol, que puede traducirse como Protocolo de Oficina Postal y que suele mencionarse por sus siglas POP, se utiliza en el ámbito de la informática. Se trata de un protocolo empleado por los clientes de correo electrónico para recibir y descargar los mensajes que se encuentran alojados en un servidor de tipo remoto.

Debido a que las dos primeras versiones del protocolo quedaron obsoletas con el paso del tiempo, hoy se lo suele indicar simplemente como POP3. Gracias al POP3, un usuario puede descargar el correo electrónico en su computadora (ordenador) y leerlo más adelante, sin la necesidad de estar conectado a Internet. Esta característica del protocolo era muy importante cuando la mayoría de las conexiones se concretaban a través de la línea telefónica (dial up) y eran lentas.

Lo habitual que, a través del POP3, la persona acceda a su correo y lo descargue en su computadora, borrándolo de este modo del servidor. El POP3, de todos modos, permite conservar los correos en el servidor remoto, aunque por cuestiones técnicas resulta algo incómodo.

Es importante destacar que el POP3 sólo permite recibir los mensajes, y no enviarlos. Cuando la persona desea enviar un correo, lo habitual es que el cliente que elija apele al SMTP (Simple Mail Transfer Protocol). Esto quiere decir que, al configurar una cuenta de correo electrónico en un cliente como Outlook Express, por ejemplo, se le indicará al programa que utilice el POP3 para la recepción de mensajes y el SMTP para el envío.

El POP3 descarga los mensajes eliminándolos del servidor. Los mensajes de correo electrónico ya no se encuentran disponibles por correo web o un programa de correo.

#2.Definir las caracteristicas principales de los servidores de correo Microsoft Exchange, exim, postfix, qmail y sendmail, teniendo en cuenta los siguientes aspectos: seguridad, rendimiento,sencillez de configuración, interacción con base de datos, integración con smtp, documentación disponible, tamaño de comunidad. 

**Microsoft Exchange** 
*Seguridad*: 
*Potentes motores antivirus y antispam 
*Potentes tecnologías permiten una mayor velocidad de escaneo con menor consumo de recursos del sistema.
*Alto desempeño 
*El motor asegura un mayor desempeño y estabilidad con mínimos requisitos de memoria.
*Protección completa 
*La aplicación ofrece una protección completa de Microsoft Exchange Server y es compatible con DAG (Grupo de disponibilidad de base de datos).
*Configuración flexible 
*Kaspersky Security para Microsoft Exchange ofrece una configuración flexible y fácil de usar para asegurar protección contra spam y malware que cumple con los objetivos de seguridad de su empresa.
*Compatibilidad con múltiples idiomas 
*La aplicación realiza escaneo antispam de mensajes escritos en diferentes idiomas, incluyendo conjuntos de idiomas asiáticos

*Rendimiento*:

*Sencillez configuración*:

*Interaccion con base de datos*: 

En Microsoft Exchange Server 2010, el rol de servidor Buzón de correo hospedaba las bases de datos de carpetas públicas y de buzones y también proporcionaba almacenamiento de mensajes. Ahora, en Exchange Server 2013, el rol de servidor Buzón de correo también incluye los protocoles de acceso de clientes, el servicio de transporte, las bases de datos de buzones y los componentes de mensajería unificada.
En Exchange 2013, el rol servidor Buzón de correo interactúa directamente con Active Directory, el servidor de acceso de clientes y los clientes de Microsoft Outlook en el siguiente proceso:

* El servidor Buzón de correo usa LDAP para obtener acceso a la información de la configuración del destinatario,        del servidor y de la organización desde Active Directory.
* El servidor de acceso de cliente envía solicitudes de los clientes al servidor de buzones de correo y devuelve datos del mismo a los clientes. El servidor de acceso de clientes también tiene acceso a los archivos de la libreta de direcciones en línea (OAB) en el servidor de buzones de correo mediante el uso compartido de archivos de NetBIOS. El servidor de acceso de clientes envía mensajes, datos de disponibilidad, configuraciones de perfil de cliente y los datos OAB entre el cliente y el servidor de buzones de correo.
* Los clientes de Outlook dentro del firewall, acceden al servidor Acceso de clientes para enviar y recuperar mensajes. Los clientes de Outlook que están fuera del firewall pueden tener acceso al servidor de acceso de clientes mediante Outlook Anywhere (que utiliza el RPC sobre el componente proxy HTTP).
* Se puede acceder a los buzones de correo de las carpetas públicas a través de RPC por HTTP, independientemente de si el cliente está fuera o dentro del firewall.
* El PC con permisos de solo administrador recupera la información de la topología de Active Directory desde el servicio de topología de Microsoft Exchange Active Directory. También recupera información de directivas de direcciones de correo electrónico y de listas de direcciones.
* El servidor de acceso de cliente utiliza LDAP o la interfaz del proveedor de servicio de nombres (NSPI) para conectar con el servidor de Active Directory y recuperar la información de Active Directory del usuario.
* Los clientes pueden confiar en la trayectoria de rendimiento y confiabilidad avalada por los reconocimientos constantes a los productos de ESET otorgados por organizaciones de evaluación independientes, como Virus Bulletin y AV-Comparatives. ESET es líder en la industria por su promedio general de menciones VB100, habiendo recibido la primera en 1998. Las prestigiosas evaluaciones de AV-Comparatives regularmente le otorgan a ESET la categoría Advanced+ por su rendimiento general y capacidad de detección precisa.

*Integracion con smtp*:

*Documentación disponible*:

*Tamaño de la comunidad*:

**Exim**
*Seguridad*:
*Rendimiento*:
*Sencillez de configuración*:
*Integración con base de datos*:
*Documentación disponible*:
*Tamaño comunidad*:

#3.¿Que son los webmail?, enumera los mas conocidos. 

Es un servicio que permite acceder a tu cuenta de correo electrónico a través de una página web utilizando un navegador y sin descargar los mensajes al propio ordenador.

Este servicio es muy útil, ya que puedes leer, enviar y organizar tu correo electrónico desde cualquier ordenador, desde cualquier parte del mundo, con conexión a Internet.

La privacidad de los usuarios de webmail se lleva a cabo mediante la utilización de nombres de usuario y contraseña únicos.

Los principales servidores de webmail son:

* hotmail
* gmail
* yahoo