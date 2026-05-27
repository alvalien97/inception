# User Documentation

## Resumen rápido
Este proyecto despliega una pila Docker con NGINX (SSL), MariaDB y WordPress. Está diseñado para ejecutarse en una máquina virtual Debian 12 con el usuario `alvalien`.

## Requisitos
- Máquina: Debian 12 (la corrección se hará en una VM Debian).  
- Usuario: `alvalien` (la configuración de volúmenes asume `/home/alvalien/data/`).  
- Docker y docker-compose instalados.  
- Añade `127.0.0.1 alvalien.42.fr` a tu `/etc/hosts` si pruebas localmente.

## Inicio rápido
1. Clona el repositorio en un directorio vacío.  
2. Crea el archivo `.env` copiando la plantilla:  
```bash
cp inception/srcs/env.txt inception/srcs/.env
# Edita valores si es necesario:
nano inception/srcs/.env
```
3. Lanza el stack:  
```bash
make
```
4. Comprueba accesibilidad HTTPS: abre `https://alvalien.42.fr` (debería cargar el WordPress configurado).  

## Acceso a WordPress
- Admin: usa las credenciales definidas en `inception/srcs/.env` (`WORDPRESS_ADMIN` / `WORDPRESS_ADMIN_PASS`).  
- URL del admin: `https://alvalien.42.fr/wp-admin`

## Verificaciones que harán los correctores
- NGINX accesible sólo en 443 (no HTTP).  
- WordPress no debe mostrar la pantalla de instalación (ya debe estar instalado).  
- Volúmenes persistentes: los datos de MariaDB y WordPress deben persistir en `/home/alvalien/data/...` tras reinicios.

## Reinicio y persistencia
1. Reinicia la VM.  
2. Entra al directorio del repo y ejecuta `make` de nuevo para levantar los contenedores.  
3. Verifica que los cambios en WordPress y la base de datos siguen presentes.

## Notas importantes sobre `.env`
- El repositorio no incluye `inception/srcs/.env` por seguridad. Se proporciona `inception/srcs/env.txt` como plantilla.  
- Antes de la corrección, copia la plantilla a `.env` como se indica arriba. Esto es aceptable y recomendable para evitar exponer credenciales en git.

## Solución de problemas rápidos
- Si no ves la web en HTTPS: revisa que `nginx` esté en ejecución y que el contenedor esté mapeado al puerto 443.  
- Si WordPress no arranca: revisa los logs de `wordpress` y `mariadb` con `docker compose -f inception/srcs/docker-compose.yml logs <service>`.

## Contacto
Si el corrector necesita ayuda durante la defensa, el evaluado debe estar presente para explicar decisiones y ejecutar comandos si se solicita.
