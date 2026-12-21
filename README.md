[Versión 0.7.2]: #
# cuentaAtras - Cuenta atrás digital por CLI

Es una cuenta atrás CLI que al llegar a 0 empieza a contar hacia adelante para ver cuanto tiempo te has pasado.

---
## Estado del proyecto
Estructura del la cuenta atrás funcional

Actualmente TIEMPO IMPRECISO, se ha usado sleep para el desarrollo de la estructura del reloj en terminal. En próximas mejoras se vinculará el tiempo al del sistema.

### Ficheros
- cuentaAtras: fichero del código principal
- LICENSE: contenido de la licencia
- README.md: información del proyecto
- .gitignore: define elementos a ignorar

---
## Instalación
No requiere instalación

### Lenguaje
- Bash
### Dependencias
No tiene dependencias
### Sistemas operativos compatibles
Probado en:
- Debian
- Fedora

---
## Uso
Para usarlo solamente hay que llamar al script y añadirle 3 argumentos: horas, minutos y segundos respectivamente.

### Ejemplo de uso

- Se deben definir los 3 argumentos, usando ceros en los que no queramos usar.
```bash
        ./cuentaAtras 1 6 23
```
- Ejecutará una cuenta atrás de 1 hora, 6 minutos y 23 segundos.
```bash
        ./cuentaAtras 0 6 0
```
- Ejecutará una cuenta atrás de 0 horas, 6 minutos y 0 segundos.

---
## Recomendación
Para un uso mas ágil se puede crear una carpeta para script de forma que todos los que se añadan se puedan llamar desde la propia terminal como cualquier otro comando.

Esto se puede conseguir añadiendo a ~/.bashrc la línea:

```bash
    export PATH=$PATH:/ruta/a/carpeta/con/scripts
```

---
## Licencia
Este proyecto está licenciado bajo GPLv2 - consulta el archivo LICENSE para más detalles.

---
## Autor
>**Alex**
- Github: [https://github.com/4lexKy](https://github.com/4lexKy)
- Email: [alex.correu@pm.me](mailto:alex.correu@pm.me)

---
