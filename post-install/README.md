## Archivos necesarios post-instalación

### Containers autostart

El archivo **docker-compose.yml** ejecuta los contenedores automáticamente. De esta forma la aplicación está lista para usar cuando enciende el módulo.

El archivo debe copiarse al directorio:

`/var/sota/storage/docker-compose/docker-compose.yml`

Se puede verificar el correcto inicio del servicio una vez encendido el módulo con el comando:

```
systemctl status docker-compose.service
```

### CAN0 autostart

Crear y editar el archivo `80-can-rules` para que refleje:

```
$ cat /etc/udev/rules.d/80-can.rules
ACTION=="add", SUBSYSTEM=="net", KERNEL=="can0", \
  RUN+="/sbin/ip link set can0 type can bitrate 250000 restart-ms 100", \
  RUN+="/sbin/ip link set can0 up"
```

Verificar que la interfaz está habilitada:

```
ip link show can0
```