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
