# Acerca de

**Citas Médicas (CLI/Java)** es una aplicación de consola que simula un sistema de administración de citas para un consultorio clínico.  
Permite:

- ✅ Dar de alta **doctores**  
- ✅ Dar de alta **pacientes**  
- ✅ **Crear citas** con fecha y hora  
- ✅ **Relacionar** una cita con un doctor y un paciente  
- ✅ **Control de acceso** (solo administradores con usuario/contraseña)

**Persistencia:** archivos CSV en la carpeta `db/` (no se suben al repo; el sistema los recrea si faltan).  
**Seguridad:** si `db/usuarios.csv` no existe o está vacío, se crea el usuario **admin / admin123** (hash SHA-256).

## Alcance
- Uso educativo / demostrativo de conceptos básicos en Java (I/O, colecciones, fechas, CLI, hashing).
- No incluye concurrencia avanzada ni base de datos relacional.

## Requisitos
- Java **17+** (ideal JDK 21)
- (Opcional) Maven o Gradle para empaquetar **FAT JAR**




---

## Contenido para **Guías** (copiar/pegar)

```markdown
# Guías

Esta guía cubre: **instalación**, **ejecución**, y cómo crear un **FAT JAR** (ejecutable) desde el código del repositorio.

---

## 1) Instalación y configuración

### Requisitos
- Java **JDK 17+** (recomendado JDK 21)
- Git

### Clonar el repositorio
```bash
git clone https://github.com/<TU_USUARIO>/<TU_REPO>.git
cd <TU_REPO>

