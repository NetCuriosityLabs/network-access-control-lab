# Network Access Control Lab

Laboratorio individual de control de acceso a la red en GNS3. Implementación de IEEE 802.1X con FreeRADIUS, MikroTik CHR y Cisco, con segmentación dinámica por identidad.

![Topología](evidence/E11_topologia_final_NAT.png)

## Objetivo
Autenticar usuarios antes de conceder acceso y separar los privilegios de trabajadores e invitados. El recurso protegido es una intranet Nginx en Docker.

## Arquitectura
- Cisco c7200: RoaS, DHCP, ACL y PAT.
- Cisco IOSvL2: distribución y trunks 802.1Q.
- MikroTik CHR: autenticador 802.1X y VLAN dinámica.
- FreeRADIUS 3.0.26: AAA; PEAP/MSCHAPv2 con PKI propia.
- Ubuntu Server: suplicante wpa_supplicant y servidor Nginx.

## Resultados

| Escenario | VLAN | Resultado |
|---|---|---|
| Trabajador | 110 | HTTP 200, Internet y DNS |
| Invitado | 120 | Intranet bloqueada, Internet y DNS |
| Sin autenticación, DHCP | Ninguna autorizada | Sin DHCPOFFER |
| Sin autenticación, IP estática | Ninguna autorizada | Sin resolución ARP ni acceso |

La misma MAC virtual y el mismo puerto ether3 recibieron VLAN distintas según identidad. Accounting-Response observado; no se auditó la sesión completa. El rechazo PAP local se comprobó; rechazo EAP con clave incorrecta, caída RADIUS y Wireshark quedaron pendientes.

## Evidencias
- [Autorización trabajador](evidence/E46_sesion_trabajador_VLAN_110.png)
- [Autorización invitado](evidence/E53_sesion_invitado_VLAN_120.png)
- [DHCP tras 802.1X](evidence/E52_invitado_EAP_DHCP_DORA.png)
- [ACL y DHCP](evidence/E55_ACL_final_y_DHCP_binding.png)
- [DHCP sin autenticación](evidence/E62_DHCP_sin_autenticacion.png)
- [IP estática sin autenticación](evidence/E63_IP_estatica_sin_autenticacion.png)

## Documentacion técnica

El informe técnico describe la arquitectura, los protocolos, la configuracion, las evidencias, las incidencias y las conclusiones del laboratorio.

[Consultar informe técnico completo (PDF).](docs/Informe NAC 8021X FreeRADIUS.pdf)
## Límites
NAC básico basado en identidad; no evalúa postura de dispositivos. PEAP/MSCHAPv2 fue elegido para aprendizaje. No se afirma que este entorno sea una arquitectura Zero Trust completa.

## Autor
Bastian Poblete — Proyecto individual Telecomunicaciones.
