# ViajeSeguro

Base de un sistema de reserva de pasajes de bus, hecha con Spring Boot y MySQL.

## Qué tiene hoy

- **Entidades JPA:** `Ciudad`, `MarcaBus`, `Bus`, `Ruta` y `Horario`, mapeadas a las tablas `tb_ciudad`, `tb_marca_bus`, `tb_bus`, `tb_ruta` y `tb_hoario`.
- **Relaciones:** una marca tiene muchos buses, y cada ruta une una ciudad de origen con una de destino, con duración y precio.
- **Repositorios:** `CiudadRepository`, `MarcaBusRepository`, `BusRepository` y `RutaRepository`, sobre Spring Data JPA.
- **Vistas:** el proyecto ya incluye Thymeleaf, pero todavía no tiene controladores ni pantallas.

## Tecnologías

Java 21, Spring Boot 3.5, Spring Data JPA, Thymeleaf, MySQL y Maven (wrapper incluido).

## Cómo correrlo

1. Crea la base `bd_viajeseguro` en MySQL. Hibernate no crea las tablas (`ddl-auto=none`), así que deben existir antes.
2. Define las variables de entorno. Tienes los nombres en `.env.example`:

   | Variable | Para qué | Valor por defecto |
   |---|---|---|
   | `DB_URL` | URL JDBC de MySQL | `jdbc:mysql://localhost:3306/bd_viajeseguro` |
   | `DB_USERNAME` | Usuario de MySQL | `root` |
   | `DB_PASSWORD` | Clave de MySQL | ninguno, es obligatoria |

3. Arranca la app:

   ```bash
   ./mvnw spring-boot:run
   ```

   En Windows usa `mvnw.cmd spring-boot:run`.

## Próximos pasos

- Controladores y vistas para listar rutas y horarios.
- Completar la entidad `Horario` (hoy solo tiene su id).
- Registrar la reserva de un pasaje.
