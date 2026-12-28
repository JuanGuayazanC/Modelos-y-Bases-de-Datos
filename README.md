# Modelos y Bases de Datos (MBDA)

Agrupa las actividades académicas del curso: laboratorios, autoestudios, el parcial del segundo tercio y el proyecto.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Sobre la materia

**Modelos y Bases de Datos (MBDA)**  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas · Escuela Colombiana de Ingeniería Julio Garavito

**Profesores:** LAURA CATALINA HERRERA CORREA y MARÍA IRMA DÍAZ ROZO  
**Mantenido por:** [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

## Información académica

**Unidad académica:** Decanatura de Ingeniería de Sistemas (ISIS)  
**Centro de estudios:** Ingeniería de Software  
**Programa:** Ingeniería de Sistemas  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito  

## Estructura del proyecto

```
📦 Modelos-y-Bases-de-Datos
 ┣ 📂 Laboratorios/                            # Laboratorios del curso, en orden
 ┃ ┣ 🔗 Diseno-Conceptual-General-MBDA           # Laboratorio 01: diseño conceptual general de Adventure Works
 ┃ ┣ 🔗 Diseno-Conceptual-Extendido-MBDA         # Laboratorio 02: diseño conceptual extendido de Adventure Works
 ┃ ┣ 🔗 Diseno-Logico-Declarativo-MBDA           # Laboratorio 03: diseño lógico e integridad declarativa de Mañanitas
 ┃ ┣ 🔗 Diseno-Logico-Procedimental-MBDA         # Laboratorio 04: integridad procedimental y disparadores de Mañanitas
 ┃ ┣ 🔗 Diseno-Fisico-MBDA                       # Laboratorio 05: diseño físico, paquetes, transacciones y seguridad
 ┃ ┗ 🔗 XML-y-SQL-MBDA                           # Laboratorio 06: consultas XPath sobre un catálogo de países
 ┣ 📂 Autoestudios/                            # Autoestudios del curso
 ┃ ┣ 🔗 SQL-Basico-Consultas-MBDA                 # Autoestudio 01: consultas SQL
 ┃ ┣ 🔗 SQL-Basico-Juntas-MBDA                    # Autoestudio 02: juntas y conjuntos
 ┃ ┣ 🔗 SQL-Developer-MBDA                       # Autoestudio 03: primer acercamiento a SQL Developer y Oracle
 ┃ ┣ 🔗 PLSQL-Basico-Declarativo-MBDA             # Autoestudio 04: restricciones declarativas y disparadores en PL/SQL
 ┃ ┣ 🔗 PLSQL-Basico-Paquetes-MBDA                # Autoestudio 05: paquetes PL/SQL
 ┃ ┗ 🔗 XML-Basico-MBDA                          # Autoestudio 06: XML básico
 ┣ 📂 Parciales/                               # Parciales
 ┃ ┗ 🔗 ECI-Airlines-MBDA                        # Parcial del segundo tercio: modelo relacional de ECI Airlines
 ┣ 📂 Proyecto/                                # Proyecto del curso
 ┃ ┗ 🔗 SICEI-MBDA                               # SICEI: base de datos para la gestión académica
 ┣ ⚙️ .gitmodules                               # Rutas y URL de los submódulos
 ┗ 📄 README.md                                # Este archivo
```

## Temas del curso

El curso recorre el ciclo completo de diseño e implementación de una base de datos relacional, con extensión a XML:

- Introducción al modelo relacional.
- Diseño conceptual, general y extendido: grandes conceptos, funciones y consultas operativas.
- Diseño lógico, con integridad declarativa (restricciones y llaves) y procedimental (disparadores y acciones referenciales).
- Diseño físico: componentes empaquetados, transacciones y seguridad por roles.
- Normalización.
- XML: consultas XPath, esquemas DTD e integración de datos semiestructurados a un modelo relacional.

## Cosas a tener en cuenta

- Los autoestudios 1 y 2 se resolvieron en SQLZoo, y el 5 y el 6 quedaron sin código; por eso aquí solo están el 3 y el 4.
- El modelado se hace en Astah, y cada regla de integridad implementada en SQL también queda en el diseño.
- La convención de nombres de restricciones (`PK_`, `UK_`, `FK_`, `CK_`) se mantiene del primer laboratorio al último.
- El desarrollo va por ciclos: primero un subconjunto del dominio (un CRUD o un área) y luego se extiende, en vez de construir todo el modelo de una vez.

## Herramientas

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/oracle/oracle-original.svg" width="60" alt="Logo de Oracle" title="Oracle Database" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqldeveloper/sqldeveloper-original.svg" width="60" alt="Logo de SQL Developer" title="SQL Developer" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/xml/xml-original.svg" width="60" alt="Logo de XML" title="XML" />&nbsp;&nbsp;
  <img src="https://astah.net/wp-content/themes/AstahWP/assets/favicon/apple-touch-icon.png" width="60" alt="Logo de Astah" title="Astah" />
</p>

- **Oracle Database y SQL Developer:** SQL y PL/SQL desde el diseño lógico en adelante, en los laboratorios, los autoestudios, el parcial y el proyecto.
- **XML y XPath:** el laboratorio 6 y el DTD del proyecto.
- **[Astah](https://astah.net/):** modelos conceptuales y lógicos de todas las actividades.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

> [!TIP]
> En GitHub, al entrar a la carpeta de una actividad se abre su repositorio, con su propio README.

## Acceso y aportes

Si quieres ver las actividades o contribuir, [abre un issue](https://github.com/JuanGuayazanC/Modelos-y-Bases-de-Datos/issues/new) en este repositorio.

Explora, estudia y colabora. 🌱
