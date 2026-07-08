# Proyecto de Configuración de VLAN y Políticas de Acceso

## Descripción

Este proyecto tiene como objetivo implementar una red con VLANs y políticas de acceso para mejorar la seguridad y la administración de la infraestructura de red. Se realiza utilizando Cisco Packet Tracer para simular la configuración de switches y dispositivos de red.

---

## Requisitos

Para ejecutar este proyecto se necesita el siguiente software:

- Cisco Packet Tracer 8.2 o superior
- Sistema operativo Windows, Linux o macOS
- Git (opcional para control de versiones)
- Visual Studio Code (opcional para editar archivos)

---

## Instalación

1. Instalar Cisco Packet Tracer.
2. Clonar el repositorio.

```bash
git clone https://github.com/usuario/proyecto-vlan.git
```

3. Entrar a la carpeta del proyecto.

```bash
cd proyecto-vlan
```

4. Abrir el archivo `.pkt` con Cisco Packet Tracer.
5. Ejecutar la simulación y verificar la conectividad.

Ejemplo de configuración de una VLAN:

```bash
Switch(config)# vlan 10
Switch(config-vlan)# name ADMINISTRACION
Switch(config-vlan)# exit
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

---

## Resultado esperado

Después de la configuración:

- Los dispositivos estarán organizados por VLAN.
- Solo los equipos autorizados podrán comunicarse según las políticas de acceso.
- La red funcionará correctamente con la segmentación configurada.
<img width="1365" height="555" alt="Captura png" src="https://github.com/user-attachments/assets/6faadd46-7d9a-4c45-abc4-5f4fd496166a" />


## Licencia

Este proyecto está bajo la licencia MIT.

```
MIT License

Copyright (c) 2026
