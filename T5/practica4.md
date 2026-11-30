1. REQUISITOS FUNCIONALES.

RF-1 Gestión de usuarios y acceso
- RF-1.1 Registrarse como nuevo paciente en el sistema
- RF-1.2 Iniciar sesión con correo electrónico o usuario y contraseña
- RF-1.3 Cerrar sesión en el sistema
- RF-1.4 Recuperar contraseña olvidada
- RF-1.5 Ver y modificar datos del perfil personal

RF-2 Gestión de citas médicas
- RF-2.1 Buscar doctores por especialidad, nombre o disponibilidad
- RF-2.2 Consultar horarios disponibles de un doctor
- RF-2.3 Reservar una cita médica en un hueco disponible
- RF-2.4 Ver citas próximas y citas pasadas del usuario
- RF-2.5 Cancelar una cita reservada
- RF-2.6 Reprogramar la fecha o la hora de una cita existente

RF-3 Gestión de agenda médica
- RF-3.1 Configurar días y franjas horarias de consulta
- RF-3.2 Consultar agenda de citas del doctor
- RF-3.3 Actualizar el estado de una cita (completada, cancelada o no asistida)
- RF-3.4 Añadir notas básicas de la consulta

RF-4 Gestión de clínica y usuarios
- RF-4.1 Dar de alta a un nuevo doctor
- RF-4.2 Modificar datos o especialidad de un doctor
- RF-4.3 Dar de baja o desactivar a un doctor
- RF-4.4 Gestionar especialidades médicas disponibles
- RF-4.5 Consultar y filtrar todas las citas de la clínica
- RF-4.6 Gestionar cuentas de pacientes (consultar, activar o desactivar)

RF-5 Notificaciones
- RF-5.1 Enviar confirmación al reservar o reprogramar una cita
- RF-5.2 Enviar aviso al cancelar una cita
- RF-5.3 Enviar recordatorio previo a la cita

2. ACTORES Y CASOS DE USO.

Actores
- Paciente: persona que utiliza el sistema para buscar especialistas, reservar citas y gestionar las suyas.
- Doctor: profesional médico que configura su disponibilidad horaria, revisa su agenda y actualiza el estado de las citas.
- Administrador: persona encargada de gestionar doctores, especialidades y supervisar las citas y usuarios de la clínica.
- Sistema de Notificaciones: sistema externo que envía confirmaciones, avisos o recordatorios al paciente.

Casos de Uso por actor

Paciente
- Registrarse en el sistema
- Iniciar sesión
- Cerrar sesión
- Recuperar contraseña
- Ver y modificar perfil personal
- Buscar doctores y consultar disponibilidad
- Reservar cita médica
- Consultar citas próximas e historial
- Cancelar cita
- Reprogramar cita

Doctor
- Iniciar sesión
- Cerrar sesión
- Configurar disponibilidad horaria
- Consultar agenda de citas
- Actualizar estado de cita y registrar notas básicas

Administrador
- Iniciar sesión
- Cerrar sesión
- Gestionar doctores (alta, baja)
- Gestionar especialidades médicas
- Consultar y filtrar citas de la clínica
- Gestionar cuentas de pacientes

Sistema de Notificaciones
- Enviar confirmación, aviso o recordatorio de cita

3. DIAGRAMA CASOS DE USO.

![Diagrama de Casos de Uso](./diagrama-casos-uso.drawio.png)