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
_Distribución tomando en cuenta el [Análisis transaccional](https://github.com/BDDAvanzadas-P-AA2020/casoalquilervideos-Scoowy/wiki/An%C3%A1lisis-Transaccional#matriz-cruzada-transaccionesrelaciones)_  
  
Teniendo en cuenta las tablas criticas `Pelicula` y `Ejemplar`, se decidió asignarles un disco único a cada tabla, para una mayor velocidad de acceso a la edición y lectura de los datos.  

Así mismo en muchas de las transacciones realizadas sobre la tabla `Pelicula`, estan relacionadas con las tablas de `Director`, `Participantes` y `Actor`, por consecuencia decidí incluir estas tablas dentro del mismo disco donde se encuentra la tabla `Pelicula`.  
  
Otro disco que contenga toda la tabla de `Socio`, al no conocer el numero exacto de clientes que pueda tener el local se decidió darle todo el espacio de un disco.  
  
La tabla `Alquiler` se guarda en un disco aparte por motivos similares a la tabla `Socio`, no se conoce el numero máximo de alquileres que se realizaran en el local.


