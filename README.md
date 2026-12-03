# Proyecto final: Aprovisionamiento de servidores web con Ansible en Azure

Proyecto del curso **Primeros pasos con Ansible usando Azure (Udacity)**.

## Objetivo

Automatizar la configuracion de tres maquinas virtuales Linux alojadas en Microsoft Azure mediante Ansible, ejecutado desde una cuarta maquina de control (`ansible-master`). El playbook configura reglas de firewall, comprueba un directorio y aplica un rol personalizado para instalar y configurar Nginx.

## Arquitectura

- **Controlador:** `ansible-master` (ejecuta Ansible).
- **Nodos administrados:** `ansible-1`, `ansible-2` y `ansible-3` (grupo de inventario `azure`).
- **Sistema utilizado en el laboratorio:** Red Hat Enterprise Linux 9.4.
- **Acceso:** mediante conectividad SSH desde el controlador a las direcciones IP privadas de los nodos.

> Las direcciones privadas incluidas en `inventory.ini` corresponden al laboratorio utilizado. Deben actualizarse si las maquinas cambian de IP o si se reproduce el proyecto en otro entorno. No se incluyen credenciales en este repositorio.

## Estructura del repositorio

```text
.
├── ansible.cfg
├── inventory.ini
├── playbook.yml
├── group_vars/
│   └── azure.yml
└── roles/
    └── webserver/
        ├── handlers/main.yml
        ├── tasks/main.yml
        ├── templates/nginx.conf.j2
        └── vars/main.yml
```

## Funcionalidades implementadas

1. Ejecutar el playbook sobre el grupo `azure`.
2. Configurar los puertos **80** y **443** mediante `ansible.posix.firewalld`, usando el bucle sobre la variable de grupo `ports`, con reglas permanentes e inmediatas.
3. Comprobar la existencia de `/var/www/html/www.companyplus.com` y mostrar mensajes condicionales mediante `debug`.
4. Aplicar el rol `webserver` para instalar Nginx usando la variable de rol `webserver: nginx`.
5. Crear mediante un bucle los directorios `www.companyplus.com` y `www.companypulsar.com`, con propietario y grupo `nginx` y permisos `0770`.
6. Generar la configuracion de Nginx a partir de `nginx.conf.j2`, con `app_root`, `server_name` y `document_root`.
7. Validar la configuracion de Nginx y reiniciar el servicio mediante handlers cuando cambia la plantilla.

El rol tambien incorpora una pagina sencilla de prueba para facilitar la comprobacion del servidor web.

## Requisitos previos

- Cuatro maquinas virtuales Linux accesibles dentro de la red de Azure (una de control y tres nodos).
- Ansible instalado en la maquina de control.
- Acceso SSH funcional desde `ansible-master` a los nodos y privilegios `sudo` para las tareas que los requieren.
- Coleccion `ansible.posix` instalada:

```bash
ansible-galaxy collection install ansible.posix
```

- Conectividad y repositorios de paquetes necesarios para instalar Nginx y, si procede, `firewalld`.

## Como ejecutar

Desde la maquina de control, dentro del directorio del proyecto:

```bash
git clone https://github.com/Terminator26-AC/Proyecto-Final-Ansible-Azure.git
cd Proyecto-Final-Ansible-Azure
ansible-galaxy collection install ansible.posix
ansible-inventory -i inventory.ini --graph
ansible -i inventory.ini azure -m ping
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml
```

**Antes de ejecutar:** revisar `inventory.ini`, configurar el metodo de autenticacion SSH apropiado y comprobar que los tres nodos esten encendidos y accesibles. El modulo `ping` de Ansible verifica la conectividad de Ansible, no ICMP.

## Verificaciones recomendadas

- Confirmar que la ejecucion termina con `failed=0` y `unreachable=0` en los tres nodos.
- Verificar que Nginx esta activo y que la configuracion pasa `nginx -t`.
- Comprobar las reglas de firewall para los puertos 80 y 443.
- Probar la respuesta HTTP de cada servidor desde una maquina con acceso a su red.
- Ejecutar una segunda vez el playbook para evaluar la **idempotencia**. Registrar y justificar cualquier cambio persistente.

**Estado de las pruebas:** la publicacion y descarga del repositorio en GitHub se han comprobado. La ejecucion actual del playbook en las tres maquinas Azure queda pendiente de una nueva comprobacion; este documento no afirma que se haya ejecutado de nuevo tras la entrega.

## Nota sobre el material de partida

Durante la preparacion del proyecto no se pudo acceder al repositorio de inicio indicado en las instrucciones del curso. Por ello, se elaboro una plantilla propia `roles/webserver/templates/nginx.conf.j2` que utiliza las tres variables exigidas por la rubrica. **No se ha verificado que su bloque de configuracion sea identico al archivo de inicio oficial.** Se ha solicitado aclaracion al soporte del curso y esta pendiente de respuesta.

## Seguridad y reproduccion

- No subir contrasenas, claves privadas ni tokens al repositorio.
- No asumir que las IP privadas del laboratorio son accesibles desde fuera de la red de Azure.
- Detener o desasignar las maquinas virtuales cuando no se utilicen para evitar consumo innecesario de recursos.

## Entrega

Repositorio: https://github.com/Terminator26-AC/Proyecto-Final-Ansible-Azure

Este README documenta la implementacion y facilita la revision, pero la validacion definitiva requiere ejecutar el playbook en el entorno correspondiente.
