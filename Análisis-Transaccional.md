# Tarea
Para el problema considere al menos las siguientes transacciones (puede incluir otras):
### Transacciones de la tarea
* Administrar Clientes
* Administrar Videos
* Registrar alquiler de video
* Registrar devolución de video
* Reporte de alquiler de videos por cada mes, ordenados por fecha de alquiler
* Listar información de videos disponibles incluido el género

### Transacciones añadidas
* Administrar ejemplares
* Listar películas en las que participe un actor
* Listar películas de un director
* Listar el numero de ejemplares por cada película
* Numero de películas dirigidas por un director
* Mostrar la información de una película incluido el director y actores

# Tablas
## Transacciones

| ID | Transacción                                                                   | Tipo          |
|:--:|-------------------------------------------------------------------------------|---------------|
|  A | Administrar clientes                                                          | Actualización |
|  B | Administrar ejemplares                                                        | Actualización |
|  C | Administrar videos                                                            | Actualización |
|  D | Listar el numero de ejemplares  por cada película                             | Consulta      |
|  E | Listar información de videos  disponibles incluido el género                  | Consulta      |
|  F | Listar películas de un director                                               | Consulta      |
|  G | Listar películas en las que  participe un actor                               | Consulta      |
|  H | Mostrar la información de una  película incluido el director y actores        | Consulta      |
|  I | Numero de películas dirigidas  por un director                                | Consulta      |
|  J | Registrar alquiler de video                                                   | Actualización |
|  K | Registrar devolución de video                                                 | Actualización |
|  L | Reporte de alquiler de videos  por cada mes, ordenados por  fecha de alquiler | Consulta      |

_Ordenado de A-Z por el nombre de la transacción_

---

## Matriz cruzada transacciones/relaciones
| Transacción                                                                   | Actor | Alquileres | Director | Ejemplar | Participantes | Pelicula | Socio | Nro. Tablas por transacción |
|-------------------------------------------------------------------------------|:-----:|:----------:|:--------:|:--------:|:-------------:|:--------:|:-----:|:---------------------------:|
| Administrar Clientes                                                          |   X   |            |          |          |               |          |       |                             |
| Administrar Videos                                                            |   x   |            |          |          |               |          |       |                             |
| Registrar alquiler de video                                                   |       |            |          |          |               |          |       |                             |
| Registrar devolución de video                                                 |       |            |          |          |               |          |       |                             |
| Reporte de alquiler de videos  por cada mes, ordenados por  fecha de alquiler |       |            |          |          |               |          |       |                             |
| Listar información de videos  disponibles incluido el género                  |       |            |          |          |               |          |       |                             |
| Listar películas en las que  participe un actor                               |       |            |          |          |               |          |       |                             |
| Listar películas de un director                                               |       |            |          |          |               |          |       |                             |
| Listar el numero de ejemplares  por cada película                             |       |            |          |          |               |          |       |                             |
| Numero de películas dirigidas  por un director                                |       |            |          |          |               |          |       |                             |
| Mostrar la información de una  película incluido el director                  |       |            |          |          |               |          |       |                             |
| Nro. Transacciones por tabla                                                  |       |            |          |          |               |          |       |                             |