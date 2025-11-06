# Documentación Técnica – Modelado de Bases de Datos

Este documento presenta la descripción técnica de dos proyectos de bases de datos relacionales desarrollados bajo los principios de normalización (hasta Tercera Forma Normal), integridad referencial y buenas prácticas de diseño lógico.

Los proyectos son:
1. Gimnasio 
2. Plataforma de Streaming

---

## 1. Gimnasio 

### Descripción general

El sistema **Gimnasio** tiene como objetivo gestionar la información de socios, entrenadores, rutinas y membresías de un gimnasio.  
Permite registrar pagos, planes de entrenamiento y clases dirigidas, asegurando la trazabilidad y consistencia de los datos.

### Conceptos técnicos aplicados

- **Modelo relacional:** La base de datos está compuesta por entidades relacionadas mediante claves primarias y foráneas.
- **Normalización (3FN):** Se eliminaron redundancias y dependencias parciales, garantizando que cada tabla almacene solo información de una entidad o relación específica.
- **Integridad referencial:** Todas las relaciones entre tablas (por ejemplo, socio–membresía, rutina–ejercicio) se controlan mediante claves foráneas.
- **Restricciones de negocio:** Se implementan mediante reglas y validaciones que aseguran la coherencia de los datos (por ejemplo, un socio solo puede tener una membresía activa).

### Decisiones de diseño

- Se decidió crear una tabla **TiposMembresia** para separar los tipos de planes (mensual, anual, premium) y permitir escalabilidad futura.  
- Las rutinas y ejercicios se modelaron con una tabla intermedia **RutinaEjercicios** para manejar la relación muchos a muchos.  
- Se incluyó **Pagos** para controlar los pagos y relacionarlos con la membresía activa de cada socio.  
- Los entrenadores tienen una relación uno a muchos con los socios para permitir la asignación de varios clientes.

### Tablas normalizadas (3FN)

| Tabla | Descripción |
|-------|--------------|
| Socios | Información de los socios del gimnasio. |
| Entrenadores | Datos de los entrenadores. |
| Planes_Membresia | Tipos de planes disponibles (mensual, anual, premium, etc.). |
| Membresias | Membresías activas de cada socio. |
| Ejercicios | Ejercicios disponibles en el gimnasio. |
| Rutinas | Rutinas personalizadas por socio. |
| Rutina_Ejercicios | Relación entre rutinas y ejercicios. |
| Pagos | Registro de pagos realizados por los socios. |



## 2. Plataforma de Streaming

### Descripción general

El sistema de **Streaming** gestiona usuarios, suscripciones y contenido (películas y series).  
Busca mantener la integridad de los datos y facilitar consultas sobre usuarios activos, contenido popular y actores participantes.

### Conceptos técnicos aplicados

- **Modelo entidad-relación:** Diseño que representa las entidades principales (usuarios, contenido, suscripciones, actores, categorías).  
- **Relaciones muchos a muchos:** Implementadas a través de tablas intermedias (por ejemplo, ContenidoActores, HistorialVisualizaciones).  
- **Dependencias funcionales controladas:** Cada atributo depende completamente de la clave primaria de su tabla.  
- **Integridad de dominio:** Se definieron tipos de datos adecuados y restricciones para cada atributo (por ejemplo, fechas, montos, nombres, etc.).

### Decisiones de diseño

- Se creó la tabla **Planes** para almacenar los tipos de suscripción y su precio.  
- **Contenido** centraliza la información de películas y series, cada una con una única categoría.  
- La relación entre contenido y actores se maneja con la tabla **ContenidoActores**.  
- Se agregó **HistorialVisualizaciones** para registrar el historial de reproducción de cada usuario, lo que permite análisis de comportamiento.

### Tablas normalizadas (3FN)

| Tabla | Descripción |
|-------|--------------|
| Usuarios | Información de los usuarios de la plataforma. |
| Planes | Tipos de planes de suscripción disponibles. |
| Categorias | Géneros o categorías del contenido. |
| Contenidos | Registro de películas o series. |
| Actores | Información de los actores del contenido. |
| Contenido_Actores | Relación entre contenido y actores. |
| Historial_Reproduciones | Historial de reproducciones por usuario. |



## Conclusiones

Ambos modelos aplican los principios del diseño relacional, priorizando:
- La **coherencia e integridad de los datos**.  
- La **escalabilidad** ante futuras ampliaciones.  
- La **eliminación de redundancias** mediante la normalización.  
- La **facilidad para consultas y reportes** en entornos empresariales reales.

---

## Tecnologías y herramientas utilizadas

- **Gestor de base de datos:** MySQL / PostgreSQL  
- **Herramientas de modelado:** MySQL Workbench / DBeaver  
- **Lenguaje de consulta:** SQL  
- **Formatos de evidencia:** .png (diagramas E-R), .sql (scripts de creación)
