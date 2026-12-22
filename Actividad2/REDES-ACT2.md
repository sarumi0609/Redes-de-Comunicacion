
| Sede            | Puerto en `SW-WAN` | VLAN | Subred            | IP de plataforma | IP de la sede  |
| --------------- | ------------------ | ---: | ----------------- | ---------------- | -------------- |
| Norte, validado | `Fa0/1`            |  101 | `10.60.255.0/30`  | `10.60.255.1`    | `10.60.255.2`  |
| Centro          | `Fa0/2`            |  102 | `10.60.255.4/30`  | `10.60.255.5`    | `10.60.255.6`  |
| Sur             | `Fa0/3`            |  103 | `10.60.255.8/30`  | `10.60.255.9`    | `10.60.255.10` |
| Austral         | `Fa0/4`            |  104 | `10.60.255.12/30` | `10.60.255.13`   | `10.60.255.14` |

## Configura la LAN de participantes de Norte

Una sede Norte tiene **420 participantes cableados**. Con el crecimiento del 50 %, debe soportar **630 equipos más el gateway**. Una `/23` ofrece 510 direcciones útiles, así que usaremos una **`/22`**, que ofrece 1.022.

|Dato|Valor para Norte|
|---|---|
|VLAN de participantes|`20`|
|Subred|`10.60.0.0/22`|
|Máscara|`255.255.252.0`|
|Gateway en `R-Norte`|`10.60.0.1`|
|IP de prueba en `PC-Norte`|`10.60.0.10`|

Anota en el plan VLSM **`10.60.0.0/21` como bloque reservado para la sede Norte 01**. La VLAN de participantes ocupa la primera `/22` de ese bloque. El espacio restante permite asignar subredes a personal, Wi-Fi y gestión.

## Configura las LAN de Centro y Sur

|Dato|Centro|Sur|
|---|---|---|
|VLAN de participantes|`20`|`20`|
|Participantes proyectados|1.470|930|
|Subred de participantes|`10.60.32.0/21`|`10.60.128.0/22`|
|Máscara|`255.255.248.0`|`255.255.252.0`|
|Gateway|`10.60.32.1`|`10.60.128.1`|
|IP de prueba del PC|`10.60.32.10`|`10.60.128.10`|

**Para el plan VLSM**, anota las reservas propuestas de sede completa: **Centro 01 `10.60.32.0/20`** y **Sur 01 `10.60.128.0/21`**. En los equipos configura las máscaras de la tabla, que son las de la **VLAN de participantes**. Así queda espacio para personal, Wi-Fi y gestión.

---
## Migra los servidores a la plataforma nacional

Vamos a reutilizar los cuatro servidores que siguen conectados a Austral. Propongo **VLAN 50 para DNS, FTP y correo** y **VLAN 70 para el portal web**. Así, cuando apliquemos las reglas de acceso, podremos controlar el portal por separado.


| Servidor        | Puerto en `SW-Plataforma` | VLAN | IP nueva       | Máscara           | Gateway       |
| --------------- | ------------------------- | ---: | -------------- | ----------------- | ------------- |
| `Server_DNS`    | `Fa0/1`                   |   50 | `10.60.240.10` | `255.255.255.0`   | `10.60.240.1` |
| `Server_FTP`    | `Fa0/2`                   |   50 | `10.60.240.12` | `255.255.255.0`   | `10.60.240.1` |
| `Server_Correo` | `Fa0/3`                   |   50 | `10.60.240.13` | `255.255.255.0`   | `10.60.240.1` |
| `Server_HTTP`   | `Fa0/4`                   |   70 | `10.60.241.11` | `255.255.255.224` | `10.60.241.1` |


---
## A15. Matriz de decisiones tecnológicas — Conecta Barrio

La matriz reúne las 11 tecnologías del enunciado de la Actividad Grupal 2. Las prioridades se asignaron según el impacto de cada problema en la seguridad, la continuidad y el funcionamiento de la red. Las pruebas realizadas corresponden al alcance indicado en cada fila.

| Tecnología | Problema y prioridad | Alternativa evaluada | Decisión y justificación | Evidencia o prueba propuesta | Limitación o riesgo residual |
|---|---|---|---|---|---|
| **1. QoS** | Las descargas simultáneas pueden aumentar el retardo de las aplicaciones interactivas. **Media.** | Servicio de mejor esfuerzo, con el mismo tratamiento para todo el tráfico. | **Diseñar.** Clasificar el tráfico IP con DSCP y asignar colas según el tipo de servicio. Evaluar CoS en las troncales si los equipos lo admiten. [RFC 2474](https://www.rfc-editor.org/info/rfc2474/) | **Prueba propuesta.** Comparar retardo y pérdida del tráfico interactivo durante descargas simultáneas, con y sin la política. | Queda pendiente medir la congestión y el efecto de la política. |
| **2. VPN IPsec** | El tráfico entre sedes podría atravesar una WAN no confiable. **Alta.** | AH para autenticación e integridad. | **Diseñar.** Usar IPsec sitio a sitio con ESP en modo túnel para proteger la confidencialidad e integridad del tráfico entre sedes. [RFC 4301](https://www.rfc-editor.org/info/rfc4301/) · [RFC 4303](https://www.rfc-editor.org/info/rfc4303/) | **Prueba propuesta.** Verificar el establecimiento del túnel y el acceso a los servicios autorizados desde una sede remota. | El túnel queda pendiente de implementación y validación. |
| **3. Conmutación y VLAN** | Personal, participantes y Gestión requieren segmentos separados. **Alta.** | Enrutamiento entre VLAN mediante un switch multicapa. | **Implementada en Austral.** Se configuraron las VLAN 10 Personal, 20 Participantes, 30 Wi-Fi y 40 Gestión. Las troncales 802.1Q y las subinterfaces del router permiten el transporte y el enrutamiento entre ellas. [Cisco — Enrutamiento entre VLAN con router externo](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html) | **Verificada.** Salidas de `show vlan brief`, `show interfaces trunk` y pruebas desde los equipos de Austral. | El acceso entre segmentos depende de los controles aplicados en el router. |
| **4. Firewall** | Gestión y los servidores requieren políticas que controlen el tráfico entre zonas. **Alta.** | Filtrado por ACL en las interfaces del router. | **Diseñar.** Evaluar un firewall por zonas con inspección de estado. En el piloto de Austral se usaron ACL para controlar el acceso desde Wi-Fi hacia Gestión. [Cisco — Firewall por zonas](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/98628-zone-design-guide.html) | **Prueba propuesta.** Confirmar que una sesión autorizada puede iniciarse y recibir respuesta, y que se bloquean los intentos de iniciar sesiones desde zonas sin permiso. | Queda pendiente validar el conjunto de políticas entre zonas. |
| **5. ACL** | Los participantes Wi-Fi podían llegar a un equipo de Gestión. **Alta.** | Firewall por zonas para aplicar una política más amplia. | **Implementadas en el piloto.** Se aplicaron ACL IPv4 e IPv6 en la entrada de la VLAN 30 para bloquear el acceso a la VLAN 40. [Cisco — ACL aplicadas a interfaces](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/security-vpn/security-vpn/m_sec-create-ip-apply-0.html) | **Verificadas.** Los pings a Gestión pasaron de 4/4 a 0/4 por IPv4 e IPv6. El servidor DNS mantuvo 4/4 respuestas en ambas familias. [Captura de la prueba](https://chatgpt.com/library?file_id=libfile_31012628df988191a3803d9bb56e5fb5&account_id=personal) | La prueba cubre el tráfico originado en la VLAN Wi-Fi de Austral. |
| **6. NAT** | Una futura salida a Internet requeriría traducir las direcciones IPv4 privadas. **Media.** | Enrutamiento privado para la comunicación interna entre sedes. | **Diseñar para el borde externo.** Evaluar PAT para la salida de clientes y NAT estático si se requiere publicar el portal. [RFC 3022](https://www.rfc-editor.org/info/rfc3022/) | **Prueba propuesta.** Generar tráfico desde un cliente hacia una red externa de prueba y comprobar la tabla de traducciones. | El portal se validó dentro de la red privada. La salida externa queda pendiente de prueba. |
| **7. WPA2 vs. WPA3** | La red inalámbrica original era abierta. **Alta.** | WPA3-Personal con SAE para puntos de acceso y clientes compatibles. | **Seleccionar WPA2-Personal con AES para el piloto** y dejar WPA3-Personal como alternativa de migración. [Cisco — Seguridad WLAN](https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/wlan_security.html) | **Conectividad verificada.** `Laptop-Participante-1` se conectó a la VLAN 30, obtuvo `10.60.162.6/25` por DHCP y abrió `www.conectabarrio.local`. **Evidencia pendiente.** Adjuntar una captura de la configuración del AP que muestre WPA2-Personal y AES, con la contraseña oculta. | El uso de una clave compartida requiere gestionar su distribución y renovación. WPA3 queda como alternativa evaluada. |
| **8. EtherChannel** | La caída de un enlace físico entre switches podía interrumpir el acceso de Personal. **Alta.** | LACP como alternativa de negociación del canal. | **Implementado con PAgP** entre `SW-Austral-A` y `SW-Austral-Core`, con dos enlaces físicos en `Po1`. [Cisco — EtherChannel y redundancia](https://www.cisco.com/c/en/us/support/docs/lan-switching/etherchannel/12023-4.html) | **Verificado.** Al deshabilitar `Fa0/1` en `SW-Austral-A`, `Po1` siguió activo por `Fa0/24` y `PC-Personal-1` recibió 4/4 respuestas del DNS `10.60.240.10`. Tras rehabilitar el puerto, ambos miembros volvieron a `(P)`. [Ping durante la falla](https://chatgpt.com/library?file_id=libfile_4617f567a1748191bbdd585caecd96ab&account_id=personal) · [Restauración del canal](https://chatgpt.com/library?file_id=libfile_60778905fcf08191b0a3f9b89e7be80c&account_id=personal) | La prueba cubre la caída de un enlace. La red sigue dependiendo de ambos switches y de la puerta de enlace. |
| **9. IPv6 y SLAAC** | Los clientes Wi-Fi necesitan configuración IPv6 automática y conectividad con la plataforma. **Alta.** | DHCPv6 como alternativa para administrar la asignación de direcciones. | **Implementado en el piloto.** Se usó doble pila, SLAAC con `2001:DB8:60:30::/64` y rutas estáticas IPv6 desde Austral hacia las redes de servidores. [RFC 4862](https://www.rfc-editor.org/info/rfc4862/) | **Verificado.** El portátil obtuvo una dirección IPv6 automáticamente y recibió 4/4 respuestas de los hosts `2001:DB8:60:50::10` y `2001:DB8:60:70::11`. [Captura de conectividad IPv6](https://chatgpt.com/library?file_id=libfile_2daa759584708191babe47d9cb970255&account_id=personal) | La prueba acredita alcance por dirección IPv6. La validación de DNS y HTTP sobre IPv6 queda pendiente. |
| **10. HSRP vs. VRRP** | La puerta de enlace de Austral depende de un solo router. **Alta.** | HSRP como opción de Cisco y VRRPv3 como alternativa estandarizada. Ambos permiten una puerta de enlace virtual entre routers. | **Evaluar y dejar como diseño.** La topología actual tiene una sola puerta de enlace en Austral. La falla seleccionada para la demostración fue la caída de un enlace entre switches. [Cisco — HSRP](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/network-services/network-services/m_fhp-hsrp-0.html) · [RFC 9568 — VRRPv3](https://www.rfc-editor.org/info/rfc9568/) | **Prueba propuesta.** Incorporar un segundo router, apagar el activo y verificar que los clientes conserven la conectividad mediante la puerta de enlace virtual. | La caída del router de Austral sigue siendo un punto único de falla. |
| **11. Port Security** | Otro equipo podría conectarse a un puerto cableado de usuario. **Media.** | Registro manual de una dirección MAC segura por puerto. | **Proponer un piloto.** Limitar a una MAC un puerto de acceso cableado mediante aprendizaje `sticky` y modo `restrict`. [Cisco — Port Security](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/26-x/configuration_guide/sec/b_26x_sec_9300_cg/port_security/g_how_to_configgure_port_security.html) | **Prueba propuesta.** Verificar el acceso del equipo autorizado, observar el contador de infracciones al conectar otro equipo y comprobar el acceso al volver a conectar el original. | Un reemplazo legítimo del equipo requiere actualizar la MAC autorizada. |

### Autoría y evidencias

La elaboración de la matriz, las configuraciones de AG2 descritas y las pruebas ejecutadas en Austral corresponden a **Sarumi Mora**. La situación inicial de la red Wi-Fi proviene del informe anterior y las pruebas propuestas corresponden al diseño de validación de esta actividad.