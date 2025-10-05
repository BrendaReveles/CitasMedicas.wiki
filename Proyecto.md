### Diegrama de Clases
classDiagram
    class Doctor {
      +long id
      +String nombre
      +String cedula
      +String especialidad
    }
    class Paciente {
      +long id
      +String nombre
      +String telefono
      +String correo
    }
    class EstadoCita { <<enum>> PROGRAMADA; CANCELADA; ATENDIDA }
    class Cita {
      +long id
      +long doctorId
      +long pacienteId
      +LocalDateTime fechaHora
      +EstadoCita estado
      +String notas
    }
    class Rol { <<enum>> ADMIN }
    class Usuario {
      +long id
      +String nombre
      +String username
      +String passwordHash
      +Rol rol
    }

    class CsvRepo { <<abstract>>
      -Path path
      -String header
      +ensureFile()
      #readAll() List~String~
      #writeAll(List~String~)
    }

    class DoctorRepo
    class PacienteRepo
    class CitaRepo
    class UsuarioRepo
    class DbBootstrap
    class AuthService {
      +loginAdmin(user, pass) : Usuario?
    }
    class CitaService {
      -Duration DURACION=30min
      +crearCita(doctorId, pacienteId, fechaHora, notas) : Cita
      +hayTraslape(doctorId, fechaHora) : boolean
      +cancelar(citaId) : void
    }
    class Main { <<CLI>> }

    DoctorRepo --|> CsvRepo
    PacienteRepo --|> CsvRepo
    CitaRepo --|> CsvRepo
    UsuarioRepo --|> CsvRepo

    CitaService --> CitaRepo
    CitaService --> DoctorRepo
    CitaService --> PacienteRepo
    AuthService --> UsuarioRepo

    Cita --> EstadoCita
    Usuario --> Rol


**************************************************
# Proyecto

Esta sección documenta el diseño de la aplicación: **diagrama de flujo**, **modelo de clases**, y la descripción de **clases/métodos/variables** principales.

## Diagrama de flujo (flujo principal)

```mermaid
flowchart TD
    A[Inicio] --> B[Login Admin: usuario/contraseña]
    B -->|válido| M[Menú]
    B -->|inválido| B

    M --> D1[1) Alta doctor]
    M --> P1[2) Alta paciente]
    M --> C1[3) Crear cita]
    M --> LD[4) Listar doctores]
    M --> LP[5) Listar pacientes]
    M --> LC[6) Listar citas]
    M --> CC[7) Cancelar cita]
    M --> S[0) Salir]

    D1 --> M
    P1 --> M
    C1 -->|valida doctor/paciente| M
    C1 -->|rehúsa traslape/fecha pasada| M
    LD --> M
    LP --> M
    LC --> M
    CC --> M

****************************
### Métodos destacados

AuthService

loginAdmin(username, password) : Usuario? → valida hash y rol ADMIN.

CitaService

crearCita(doctorId, pacienteId, fechaHora, notas)
Valida: fecha futura, existencia de doctor/paciente y no traslape (bloques de 30 min).

hayTraslape(doctorId, fechaHora) : boolean

cancelar(citaId) : void → cambia estado a CANCELADA.

Repos (ej. DoctorRepo/PacienteRepo/CitaRepo/UsuarioRepo)

add(entity) agrega y persiste.

all() devuelve colección en memoria.

exists(id) / get(id) (donde aplique).

findById(id) (en CitaRepo).

Variables principales (modelo)

Doctor: id, nombre, cedula, especialidad

Paciente: id, nombre, telefono, correo

Cita: id, doctorId, pacienteId, fechaHora, estado, notas

Usuario: id, nombre, username, passwordHash, rol
**********************
