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
