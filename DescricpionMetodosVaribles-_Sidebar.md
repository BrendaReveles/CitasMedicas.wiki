### 


<html>
<body>
<!--StartFragment--><html><head></head><body>
Componente | Propósito breve
-- | --
Main | CLI: login de admin, menú y orquestación de acciones.
AuthService | Autenticación de administradores (usuario/contraseña hashed).
CitaService | Reglas de negocio de citas (validaciones, choque de horario, cancelar).
CsvRepo | Utilidad base para persistencia CSV (asegura y lee/escribe archivos).
DoctorRepo | CRUD mínimo de Doctor en CSV.
PacienteRepo | CRUD mínimo de Paciente en CSV.
CitaRepo | Persistencia de Cita en CSV.
UsuarioRepo | Persistencia de Usuario, bootstrap de admin.
DbBootstrap | Crea encabezados/archivos CSV faltantes en db/.

</body></html><!--EndFragment-->
</body>
</html>