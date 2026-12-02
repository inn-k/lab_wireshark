# LAB: Análisis forense de red | Detección de ARP spoofing

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logoColor=black)
![Networking](https://img.shields.io/badge/Networking-008CFF?style=for-the-badge)
![Blue Team](https://img.shields.io/badge/Blue_Team-101345?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge)
![SOC](https://img.shields.io/badge/SOC-171434?style=for-the-badge)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge)

---

## Descripción

Análisis forense de tráfico de red que documenta la detección e investigación de un ataque de **ARP Spoofing** con suplantación de IP, realizado en un entorno controlado.  
Se utilizaron filtros de Wireshark para identificar al atacante, validar patrones anómalos y correlacionar eventos.

---

## Objetivos

- Detectar un intento de envenenamiento ARP mediante monitoreo pasivo.
- Identificar atributos del atacante a partir del tráfico capturado.
- Sustentar la conclusión forense con evidencia técnica concreta.

---

## Hallazgos

### Identificación del atacante

| Atributo | Valor |
|---|---|
| Dirección MAC | `bc:24:11:52:16:9a` |
| Sistema operativo | Linux |
| Host | `ProxmoxServe` |

### Técnicas de análisis

Filtros de Wireshark utilizados:

- `arp.duplicate-address-detected`: detecta direcciones IP duplicadas.
- `arp.opcode == 1` / `arp.opcode == 2`: separa solicitudes y respuestas ARP.
- `eth.addr == <MAC>`: aísla el tráfico de un host.
- `ip.ttl == 64`: identifica el TTL típico de sistemas Linux.

### Evidencias del ataque

- Múltiples direcciones IP asociadas a una misma MAC (envenenamiento ARP).
- Suplantación de la IP pública **8.8.8.8**.
- TTL de 64, característico de sistemas Linux.

---

## Contacto

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge)](https://github.com/inn-k)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ingrid-k/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge)](mailto:ingridkaufmannok@gmail.com)
