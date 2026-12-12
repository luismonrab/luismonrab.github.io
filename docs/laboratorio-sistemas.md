# Laboratorio de administración de sistemas

Proyecto práctico de Luis Monrabal para montar y operar servicios de infraestructura en un entorno virtualizado. El objetivo es practicar tareas reales de administración y dejar un registro claro de las decisiones, comprobaciones y aprendizajes.

> Laboratorio personal y educativo. La topología se presenta de forma general; no se publican credenciales ni direcciones de acceso.

## Entorno

| Sistema | Función en el laboratorio |
| --- | --- |
| Windows Server (DC) | Dominio Active Directory, resolución de nombres y referencia horaria de la red. |
| Windows Server (FS) | Segundo servidor Windows para las prácticas del dominio y los servicios de ficheros. |
| Windows 10 | Equipo cliente unido al dominio para las pruebas de acceso. |
| Ubuntu (LIN01) | Servidor Linux unido al dominio mediante Kerberos y SSSD. |
| Ubuntu (admin01) | Equipo de administración y referencia NTP para TrueNAS. |
| TrueNAS (NAS01) | Almacenamiento en un pool ZFS en espejo y recurso compartido SMB integrado con el dominio. |

Los equipos se conectan a una red privada de laboratorio. El dominio de práctica es `lab.test`. Los nombres y detalles de red se pueden adaptar al recrear el entorno.

## Trabajo realizado

### Dominio y acceso desde Linux

Se configuró el dominio de Active Directory y se incorporó Ubuntu como miembro. La integración usa Kerberos y SSSD, con `realmd` y `adcli` para descubrir y unir el sistema. Se comprobó la configuración con `realm list` y se validó el inicio de sesión con una cuenta del dominio.

### Hora y sincronización NTP

Se estableció una cadena de sincronización para que los sistemas mantengan una hora coherente, necesaria para Kerberos y la autenticación del dominio. Windows Server toma la hora de una fuente externa; Ubuntu se sincroniza con el servidor de referencia del laboratorio, y TrueNAS utiliza el servicio NTP de `admin01`.

Comprobaciones utilizadas durante la práctica:

```bash
chronyc sources
chronyc tracking
timedatectl
```

En Windows se consultó la fuente activa con `w32tm /query /source`.

### Red Hat Enterprise Linux: sincronización NTP y SELinux

Configuré `chronyd` en el servidor RHEL (`LIN02`) para que usara `ADMIN01` como fuente horaria interna, en lugar de consultar directamente los servidores NTP públicos.

```bash
chronyc -n sources -v
chronyc tracking
```

La primera comprobación mostró `^*` junto a `ADMIN01`, lo que indica que era la fuente seleccionada. La segunda confirmó que `LIN02` estaba sincronizado en estrato 4.

También revisé el estado de SELinux con `sestatus`. La salida confirmó que la política `targeted` estaba activa y que el modo `enforcing` se aplicaba tanto en ejecución como en la configuración persistente. No fue necesario modificar la política.

### TrueNAS, ZFS y SMB

Se creó el pool `DATOS` con dos discos en espejo y se revisó su estado con `zpool status`. También se practicó el procedimiento de sustitución de un disco y el seguimiento del resilver, observando cómo cambia el estado del pool durante la recuperación. El estado de ZFS debe comprobarse en el momento de cada práctica; no se asume aquí que el pool esté siempre `ONLINE`.

Se integró TrueNAS con Active Directory y se preparó un recurso SMB para las pruebas de copia. Se ajustaron permisos para permitir el acceso esperado desde Windows y Linux.

### Montaje y pruebas de copia

Se accedió al recurso compartido desde el cliente Windows y desde Ubuntu. En Linux se configuró el montaje persistente para que el recurso vuelva a estar disponible después de reiniciar. Se hicieron pruebas de escritura y copia de archivos, revisando también el comportamiento de los permisos al conservar atributos.

## Comprobaciones útiles

```bash
realm list
chronyc sources
chronyc tracking
zpool status DATOS
```

En Windows:

```powershell
w32tm /query /source
```

Los resultados pueden variar según el estado actual de las máquinas y del pool. Antes de dar por buena una restauración o una sustitución de disco, hay que comprobar los trabajos de resilver y el estado final de ZFS.

## Aprendizajes

- La hora y el DNS son dependencias fundamentales para unir equipos Linux a Active Directory.
- La pertenencia al dominio no sustituye la configuración de permisos del recurso SMB.
- Los permisos de archivos y las opciones de copia deben comprobarse en ambos extremos.
- Un pool degradado durante la sustitución requiere seguimiento hasta completar la reconstrucción.
- Es importante validar el montaje tras reiniciar y no limitarse a una prueba en la sesión actual.

## Siguiente etapa

El siguiente paso es ampliar la administración con Ansible: organizar el inventario por grupos de servidores, definir variables de forma segura y ejecutar tareas de comprobación antes de automatizar cambios. Las credenciales y secretos no deben guardarse en el repositorio.
