# Caso de estudio
## Alquiler de videos
![Modelo relacional](https://github.com/BDDAvanzadas-P-AA2020/casoalquilervideos-Scoowy/blob/master/Modelo%20Rel.jpg)

# Hardware
Data Storage de 24 Discos
  

## Nro de discos usados
6 discos

## Distribución de discos
| Nro discos | Tablas |
| ---------- | ------ |
| 1 | `Socio`  |
| 1 | `Pelicula` `Director` `Participantes` `Actor` |
| 1 | `Alquileres` |
| 1 | `Ejemplar` |
| 1 | _Índices_ |
| 1 | _Respaldo_ |

## Justificación
Teniendo en cuenta que se puede tener un número elevado de películas se decidió poner la tabla `Pelicula` en un disco único, junto a las tablas de `Director`, `Participantes` y  `Actor` que complementan la información de la película.  
  
Otro disco que contenga toda la tabla de `Socio`, al no conocer el numero exacto de clientes que pueda tener el local se decidió darle todo el espacio de un disco.  
  
Así mismo las tablas `Alquiler` y `Ejemplar` se almacenan en discos propios por separado.


