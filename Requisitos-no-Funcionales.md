4. Requisitos No Funcionales
A continuación se listan según atributos de calidad típicos (basados en ISO/IEC 25010 u otros modelos de calidad):

4.1. Eficiencia de Desempeño (Rendimiento y Escalabilidad)
RNF-1.1 (Rendimiento): La búsqueda de productos debe completarse en menos de 2 segundos bajo condiciones normales.
RNF-1.2 (Rendimiento): La carga de listas de proveedores con más de 500 registros no debe superar los 3 segundos.
RNF-1.3 (Rendimiento): El sistema debe procesar operaciones simultáneas sin degradar la velocidad de respuesta.
RNF-1.4 (Escalabilidad): Debe permitir la integración con módulos adicionales (facturación, predicción de demanda, etc.).
RNF-1.5 (Escalabilidad): Debe gestionar un crecimiento del 30% en la cantidad de productos registrados sin afectar el rendimiento.
4.2. Seguridad
RNF-2.1: Solo usuarios con permisos adecuados pueden modificar o eliminar registros críticos.
RNF-2.2: Se debe implementar autenticación con credenciales cifradas para garantizar acceso seguro.
RNF-2.3: Los intentos de acceso no autorizado deben registrarse y notificarse en tiempo real.
4.3. Fiabilidad (Disponibilidad)
RNF-3.1: El sistema debe estar operativo al menos el 99.5% del tiempo.
RNF-3.2: Debe soportar al menos 50 usuarios concurrentes sin afectar el rendimiento.
RNF-3.3: En caso de fallo, la recuperación no debe tardar más de 5 minutos.
4.4. Usabilidad
RNF-4.1: Un usuario nuevo debe poder registrar un producto sin ayuda externa en menos de 3 minutos.
RNF-4.2: Las alertas de productos próximos a vencer deben mostrarse automáticamente en la interfaz.
RNF-4.3: El sistema debe proporcionar mensajes claros y descriptivos ante errores o restricciones.
4.5. Mantenibilidad
RNF-5.1: Las actualizaciones deben poder implementarse sin interrumpir el servicio.
RNF-5.2: El código debe estar documentado para facilitar futuras modificaciones y escalabilidad.
4.6. Auditoría y Registro de Eventos
RNF-6.1: Todas las acciones críticas deben registrarse en un log de auditoría (usuario, fecha, acción).
RNF-6.2: Los registros deben almacenarse por al menos 6 meses para futuras auditorías.