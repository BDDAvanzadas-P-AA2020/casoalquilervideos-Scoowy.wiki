# Tarea
Para el problema considere al menos las siguientes transacciones (puede incluir otras):
### Transacciones de la tarea
* A. Administrar Clientes
* B. Administrar Videos
* C. Registrar alquiler de video
* D. Registrar devolución de video
* E. Reporte de alquiler de videos por cada mes, ordenados por fecha de alquiler
* F. Listar información de videos disponibles incluido el género

### Transacciones añadidas
* G. Listar películas en las que participe un actor
* H. Listar películas de un director
* I. Listar el numero de ejemplares por cada película
* J. Numero de películas dirigidas por un director
* K. Mostrar la información de una película incluido el director

# Tablas
## Transacciones
| ID | Transacción                                                                   | Tipo          |
|----|-------------------------------------------------------------------------------|---------------|
| A  | Administrar Clientes                                                          | Actualización |
| B  | Administrar Videos                                                            | Actualización |
| C  | Registrar alquiler de video                                                   | Actualización |
| D  | Registrar devolución de video                                                 | Actualización |
| E  | Reporte de alquiler de videos  por cada mes, ordenados por  fecha de alquiler | Consulta      |
| F  | Listar información de videos  disponibles incluido el género                  | Consulta      |
| G  | Listar películas en las que  participe un actor                               | Consulta      |
| H  | Listar películas de un director                                               | Consulta      |
| I  | Listar el numero de ejemplares  por cada película                             | Consulta      |
| J  | Numero de películas dirigidas  por un director                                | Consulta      |
| K  | Mostrar la información de una  película incluido el director                  | Consulta      |
  
---

## Matriz cruzada transacciones/relaciones
| Transacción                                                                   | Actor | Alquileres | Director | Ejemplar | Participantes | Pelicula | Socio | Nro. Tablas por transacción |
|-------------------------------------------------------------------------------|-------|------------|----------|----------|---------------|----------|-------|-----------------------------|
| Administrar Clientes                                                          |       |            |          |          |               |          |       |                             |
| Administrar Videos                                                            |       |            |          |          |               |          |       |                             |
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