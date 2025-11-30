# Sistema POS - Boutique Palansaeg

Sistema de gestión de inventario y punto de venta (POS) desarrollado para la administración de ropa de paca (piezas únicas).

## Estado del Proyecto

![Estado](https://img.shields.io/badge/Estado-En_Desarrollo-yellow)
![Versión](https://img.shields.io/badge/Versión-0.1.0-blue)

## Tabla de Contenidos

1. [Descripción General](#-descripción-general)
2. [Arquitectura](#-arquitectura)
3. [Instalación y Despliegue](#-instalación-y-despliegue)
4. [Stack Tecnológico](#-stack-tecnológico)

## Descripción General

Este sistema soluciona la problemática de gestión de inventario manual, permitiendo:

- Control de prendas únicas por código.
- Diferenciación de precios (Adquisición vs Venta).
- Automatización de cortes de caja y promociones (2x1).

## Arquitectura

El proyecto sigue una arquitectura monolítica modular basada en capas (MVC) con Spring Boot.

- **Controller:** Manejo de peticiones HTTP (API REST).
- **Service:** Lógica de negocio (Cálculos, validaciones).
- **Repository:** Persistencia de datos (JPA/Hibernate).
- **Database:** MySQL/PostgreSQL.

Puedes ver el diagrama de la base de datos en: `/docs/database-schema.md`

## 🛠 Stack Tecnológico

- **Backend:** Java 21, Spring Boot 3.
- **Base de Datos:** MySQL.
- **Herramientas:** Maven, Lombok, Gitflow.
- **Gestión:** GitHub Projects.

## Instalación y Despliegue

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/ManuHernandezDev/point-of-sale-spring-boot.git](https://github.com/ManuHernandezDev/point-of-sale-spring-boot.git)
   ```
