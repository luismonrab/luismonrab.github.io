# Automatización con Ansible

## Objetivo

Administrar los equipos de la infraestructura desde el nodo Ubuntu de administración, usando inventarios y grupos para organizar los sistemas por función. Esta fase documenta el diseño inicial; la conexión y automatización de cada tipo de equipo se irán validando por separado.

## Estado actual

- Se creó un inventario inicial llamado `inventory.ini` en el controlador Ubuntu.
- Se definió la organización de varios equipos por grupos funcionales dentro de un inventario centralizado.
- Se corrigió el uso del inventario en la línea de comandos: Ansible necesita que la ruta se indique con `-i`.
- La ejecución de tareas sobre todos los grupos todavía está en desarrollo; no se presenta como una automatización terminada.

## Comandos de consulta

Para mostrar los equipos definidos en el inventario:

```bash
ansible all -i inventory.ini --list-hosts
```

Para comprobar la conectividad de un grupo Linux cuando sus accesos estén configurados:

```bash
ansible linux -i inventory.ini -m ping
```

El módulo `ping` de Ansible comprueba que el controlador puede ejecutar una operación en el nodo remoto; no es una prueba ICMP de red.

## Organización prevista

El inventario puede agrupar los equipos, por ejemplo, en Linux, Windows y almacenamiento. Los nombres siguientes son ilustrativos y deben ajustarse a los alias del inventario privado:

```ini
[linux]
linux01
admin01

[windows]
dc01
fs01
client01

[storage]
nas01
```

Los grupos permiten ejecutar una tarea sobre un conjunto concreto y compartir variables aplicables a todos sus miembros. La pertenencia a un grupo no configura por sí sola el método de conexión: Linux suele administrarse mediante SSH; Windows requiere preparar WinRM; TrueNAS puede necesitar un método de gestión específico según la tarea.

## Siguientes pasos

1. Revisar el inventario local y confirmar que Ansible resuelve los grupos esperados.
2. Preparar y probar el acceso SSH de los nodos Linux.
3. Configurar y validar WinRM antes de administrar equipos Windows.
4. Ejecutar comprobaciones de solo lectura y revisar la salida por cada grupo.
5. Crear playbooks pequeños y validarlos en un entorno controlado antes de ampliar su alcance.

Las direcciones reales, usuarios, claves y contraseñas pertenecen al entorno privado. No se incluyen en este repositorio público; los secretos deben gestionarse fuera del inventario versionado.
