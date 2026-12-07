# 🌐 Examen Final: Fundamentos de Enrutamiento
![Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0A192F,100:1BA0D7&height=220&section=header&text=Fundamentos%20de%20Enrutamiento&fontSize=45&fontColor=ffffff&animation=fadeIn&desc=Yael%20Diomary%20Bautista%20Feliz%20-%202026-0826&descSize=18&descAlignY=60)
![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white)
![Tema](https://img.shields.io/badge/Tema-Enrutamiento%20y%20Switching-2ea44f)
![Licencia](https://img.shields.io/badge/Licencia-MIT-yellow)

Configuración de una red con VLANs, redundancia de gateway, DHCP centralizado, enrutamiento estático y seguridad de capa 2.

**Estudiante:** Yael Diomary Bautista Feliz
**Matrícula:** 2026-0826

## Topología

```mermaid
graph TD
    ISP((ISP)) --- R3[R3-DHCP]
    R3 --- R1[R1 - HSRP standby]
    R3 --- R2[R2 - HSRP activo]
    R3 --- SMC1[SMC1 - Switch multicapa]
    R1 --- SW1
    R2 --- SW2
    SW1 ===|EtherChannel 1| SW2
    SMC1 ===|EtherChannel 2| SW3
    SMC1 --- SW4
    SW4 --- WLC
    SW4 --- AP1[AP-BIBLIOTECA]
    SW4 --- AP2[AP-LOBBY]
```

## Direccionamiento

| VLAN | Nombre | Red | Gateway | Asignación |
|-----:|--------|-----|---------|------------|
| 2 | Servidores | 8.26.74.128/25 | 8.26.74.129 | Estática |
| 3 | Empleados | 8.26.74.0/25 | 8.26.74.1 | DHCP |
| 4 | Finanzas | 8.26.75.0/27 | 8.26.75.1 | DHCP |
| 5 | TI | 8.26.75.64/27 | 8.26.75.65 | DHCP |
| 6 | WIFI | 8.26.72.0/23 | 8.26.72.1 | DHCP |
| 300 | Docentes | 8.26.64.0/21 | 8.26.64.1 (HSRP) | DHCP |
| 500 | Académicos | 8.26.75.32/27 | 8.26.75.33 (HSRP) | DHCP |
| 999 | Admin-Nativa | 8.26.75.128/27 | 8.26.75.129 (HSRP) | Estática |

La VLAN 7 (Nativa) se usa en los troncales del bloque de SMC1 y para los puertos sin uso.

### Enlaces punto a punto

| Enlace | Red | R3-DHCP | Otro extremo |
|--------|-----|---------|--------------|
| R3 ↔ SMC1 | 8.26.75.96/30 | .97 | .98 |
| R3 ↔ R1 | 8.26.75.100/30 | .101 | .102 |
| R3 ↔ R2 | 8.26.75.104/30 | .105 | .106 |
| R3 ↔ ISP | 209.165.200.224/29 | .225 | .226 |

## Tecnologías implementadas

- **Router-on-a-stick** (802.1Q) en R1 y R2
- **HSRPv2**, con R2 como router activo
- **Enrutamiento inter-VLAN** con SVIs en SMC1
- **Rutas estáticas** y rutas flotantes de respaldo
- **DHCP centralizado** con relay (`ip helper-address`) y opción 43 para el WLC
- **EtherChannel LACP**
- **Rapid PVST+**, PortFast, BPDU Guard y Root Guard
- **Port Security** y **DHCP Snooping**
- **SSH v2** en SMC1

## Archivos de configuración

| Archivo | Equipo | Función |
|---------|--------|---------|
| [R1.txt](R1.txt) | R1 | Router-on-a-stick, HSRP standby |
| [R2.txt](R2.txt) | R2 | Router-on-a-stick, HSRP activo |
| [R3-DHCP.txt](R3-DHCP.txt) | R3 | Servidor DHCP, rutas estáticas, salida al ISP |
| [SMC1.txt](SMC1.txt) | SMC1 | Switch multicapa, SVIs, raíz STP, SSH |
| [SW1.txt](SW1.txt) | SW1 | Acceso Docentes y Académicos |
| [SW2.txt](SW2.txt) | SW2 | Acceso y raíz STP (VLANs 300, 500, 999) |
| [SW3.txt](SW3.txt) | SW3 | Acceso a servidores y departamentos |
| [SW4.txt](SW4.txt) | SW4 | Red inalámbrica y DHCP Snooping |


## Verificación

```
show ip interface brief
show standby brief
show etherchannel summary
show spanning-tree
show ip route
show ip dhcp binding
show port-security
show ip dhcp snooping
```

> Las credenciales de estos archivos son solo de laboratorio. No deben usarse en una red real.
