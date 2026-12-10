# Administración de Red Hat Enterprise Linux 10

## Objetivo

Práctica de administración de paquetes y repositorios en un servidor RHEL 10 del laboratorio. El trabajo está en curso.

## Progreso documentado

- Se actualizaron los metadatos de los repositorios con `dnf makecache`. La operación terminó correctamente y confirmó acceso a los repositorios BaseOS y AppStream.
- Se consultó la información del paquete `httpd` con `dnf info httpd`. Esta consulta permite comprobar la disponibilidad y los detalles del paquete antes de instalarlo.
- La salida mostró avisos de Subscription Management; quedan pendientes de revisar con más detalle mientras continúa la práctica.

## Siguiente etapa

Continuar con la gestión segura de paquetes, revisar el estado de los repositorios y practicar instalación, comprobación del servicio y configuración básica de `httpd` cuando corresponda. Documentaremos los resultados al completar cada paso.

## Alcance

Este documento refleja solo las acciones realizadas hasta ahora. No indica que `httpd` esté instalado ni que el servidor web esté configurado. No se incluyen direcciones IP, credenciales ni datos de acceso del laboratorio.
