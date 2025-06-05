**Arquitectura propuesta: Cliente-Servidor (MVC simplificado)**

Frontend (JavaScript, HTML, CSS)
   |
   v
API REST (Node.js + Express)
   |
   v
Base de datos (JSON temporal o MongoDB si aplica)

**Modelo (M)**: Turno, Cliente

**Vista (V):** Interfaz web para cliente y para administrador

**Controlador (C):** Lógica de negocio para mostrar turnos, reservar, cancelar, etc.
