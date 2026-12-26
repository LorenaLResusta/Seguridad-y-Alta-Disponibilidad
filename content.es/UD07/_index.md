---
title: "UD07. Alta disponibilidad, virtualización y continuidad de negocio"
weight: 70
---

# UD07 · Alta disponibilidad, virtualización y continuidad de negocio

Todo acaba fallando: discos, fuentes de alimentación, cables, actualizaciones, errores humanos e incluso el centro de datos completo. Lo que distingue a una infraestructura profesional no es que no falle, sino que **el servicio sobreviva al fallo** y que, si no puede hacerlo, la organización sepa cómo recuperarse. Esta unidad cierra el módulo: reutiliza el cortafuegos, el *proxy* inverso y la monitorización de las unidades anteriores para que la web de citas de *Mediterránea Dental* siga funcionando cuando se cae un componente.

Aprenderás a **medir** la disponibilidad (los «nueves», SLA, RTO y RPO), a **localizar y eliminar puntos únicos de fallo** con redundancia de hardware, virtualización, balanceo de carga (HAProxy), IP virtual (Keepalived), *clústeres* (Pacemaker, Corosync y Proxmox VE) y replicación de datos, a **vigilar** el servicio con alertas y a **planificar la continuidad de negocio** (BIA, BCP y DRP). Y, sobre todo, a **romper a propósito** cada pieza y comprobar cuánto tarda en recuperarse.

{{< ra "RA6" "RA5:h" >}}

| Página | Contenido |
|---|---|
| [Teoría](/ud07/ud07-teoria/) | Disponibilidad, SLA/SLO/SLI, SPOF, RTO/RPO, activo-pasivo y activo-activo, redundancia de hardware y de red, virtualización y Proxmox VE, VRRP y Keepalived, Pacemaker y Corosync (quórum y *fencing*), balanceo L4/L7 con HAProxy, almacenamiento compartido, DRBD, Ceph y replicación de bases de datos, escalabilidad y contenedores, monitorización, alta disponibilidad en la nube y continuidad de negocio (BCP, DRP, BIA) |
| [Prácticas](/ud07/ud07-practicas/) | Siete prácticas (disponibilidad y RAID, web de dos nodos con HAProxy, Keepalived, replicación MariaDB, Pacemaker, Proxmox VE, monitorización) y la **Tarea del proyecto**: web de citas en alta disponibilidad con prueba de fallo (ensayo de la práctica integradora INT-2) |
| [Casos de ataque y defensa](/ud07/ud07-casos/) | Inundación HTTP contra el balanceador (límite por IP en HAProxy), réplica retardada frente a borrados y *ransomware*, secuestro de la IP virtual (VRRP) |
| [Juego](/ud07/ud07-juego/) | Quiz, parejas y caza de errores para ganar la medalla |

Esta unidad enlaza con las anteriores: las copias de seguridad y el RAID de la [UD02](/ud02/ud02-teoria/), el cortafuegos y el *proxy* inverso de la [UD06](/ud06/ud06-teoria/) y el proyecto transversal [Mediterránea Dental](/guia/proyecto-clinica/).

**Duración:** 18 horas (7 h teoría · 9 h prácticas · 2 h evaluación)

> [!NOTE]
> **Las prácticas de esta unidad no se entregan.** Los conceptos básicos y las órdenes principales que aparecen en ellas entran en la prueba teórico-práctica de la unidad: consulta [qué entra en la prueba](/ud07/ud07-practicas/#qué-entra-en-la-prueba-de-esta-unidad). Esta unidad contribuye a la práctica integradora **INT-2**, que sí se entrega ([cómo se entrega y se corrige](/guia/practicas-integradoras/)).
