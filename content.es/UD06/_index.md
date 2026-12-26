---
title: "UD06. Seguridad perimetral: cortafuegos, proxy, VPN y acceso remoto"
weight: 60
---

# UD06 · Seguridad perimetral: cortafuegos, *proxy*, VPN y acceso remoto

La red de una organización ya no termina en las paredes de la oficina: la web se publica en Internet, el personal teletrabaja y las delegaciones se conectan a la sede. En esta unidad aprendes a **decidir dónde están los límites de la red**, a controlar con un **cortafuegos** qué tráfico los cruza, a intermediar la navegación y la publicación de servicios con **servidores *proxy***, y a dar **acceso remoto seguro** al personal mediante **VPN**, servidores de salto y **autenticación centralizada**. Es la unidad más extensa del módulo y su práctica final es el **perímetro de Mediterránea Dental**.

{{< ra "RA1:h" "RA3:a,b,c,d,e,f,g" "RA4:a,b,c,d,e,f,g,h" "RA5:a,b,c,d,e,f,g,h,i" >}}

| Página | Contenido |
|---|---|
| [Teoría](/ud06/ud06-teoria/) | Perímetro, zonas y DMZ; cortafuegos y niveles de filtrado; `nftables`, NAT, `firewalld`, UFW, OPNsense y cortafuegos de Windows; registros y diagnóstico; Squid, PAC/WPAD, proxy transparente e inverso (Nginx) y WAF; VPN (WireGuard, IPsec, OpenVPN, túneles SSH); servidores de salto, PAP/CHAP/EAP/Kerberos y RADIUS |
| [Prácticas](/ud06/ud06-practicas/) | Diez prácticas guiadas, autónomas y de reto (diseño de zonas, cortafuegos con `nftables`, OPNsense, diagnóstico, Squid, proxy inverso, WireGuard, SSH avanzado, FreeRADIUS y comprobación con Nmap) y la Tarea del proyecto «Perímetro de Mediterránea Dental» con rúbrica |
| [Casos de ataque y defensa](/ud06/ud06-casos/) | **DDoS**: inundación SYN contra la DMZ y límites por IP en `nftables`; interfaz de administración expuesta frente a VPN; vulnerabilidades de cortafuegos y VPN |
| [Juego](/ud06/ud06-juego/) | Quiz, parejas y caza de errores para ganar la medalla |

> [!NOTE]
> Esta unidad se apoya en las anteriores: el cifrado y los certificados de la [UD03](/ud03/ud03-teoria/), el bastionado de la [UD04](/ud04/ud04-teoria/) y la segmentación y la detección de la [UD05](/ud05/ud05-teoria/). La redundancia del propio cortafuegos se desarrolla en la [UD07](/ud07/ud07-teoria/).

**Duración:** 25 horas (9 h teoría · 14 h prácticas · 2 h evaluación)

> [!NOTE]
> **Las prácticas de esta unidad no se entregan.** Los conceptos básicos y las órdenes principales que aparecen en ellas entran en la prueba teórico-práctica de la unidad: consulta [qué entra en la prueba](/ud06/ud06-practicas/#qué-entra-en-la-prueba-de-esta-unidad). Esta unidad contribuye a la práctica integradora **INT-2**, que sí se entrega ([cómo se entrega y se corrige](/guia/practicas-integradoras/)).
