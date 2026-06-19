# Informe de Evaluación de Riesgos de Seguridad: Plan de Endurecimiento de Red (Network Hardening)

##  Resumen del Incidente y Vulnerabilidades
Una organización de redes sociales sufrió una importante violación de datos que comprometió la información personal de sus clientes. Tras la inspección de la red, se detectaron cuatro vulnerabilidades críticas:
1. Empleados compartiendo contraseñas.
2. Contraseña de administrador de la base de datos configurada por defecto.
3. Cortafuegos sin reglas establecidas para filtrar el tráfico.
4. Ausencia de Autenticación Multifactor (MFA).

---

##  Parte 1: Herramientas y Métodos de Endurecimiento de Red

Para proteger la red de la organización contra futuros ataques, se seleccionan los siguientes tres métodos de endurecimiento, los cuales abordan directamente las vulnerabilidades identificadas:

1. **Autenticación y Autorización (Implementación de MFA):** La autenticación es el proceso de verificar quién es alguien y proporciona un mecanismo para que los usuarios prueben su identidad. Esto se logra requiriendo Autenticación Multifactor (MFA).
2. **Cortafuegos de Red (Network Firewalls):** Configuración de un dispositivo físico o de software para controlar el tráfico entrante y saliente basándose en reglas predeterminadas. 
3. **Escalada y Gestión de Privilegios (Privilege Escalation):** Limitar y gestionar qué usuarios tienen privilegios de administrador. Esto incluye la obligación de cambiar contraseñas por defecto y aplicar el principio de mínimo privilegio.

---

## Parte 2: Recomendaciones y Eficacia

### Recomendación 1: Implementación de Autenticación Multifactor (MFA) y Control de Acceso
* **Por qué es eficaz:** Esta medida aborda las vulnerabilidades del uso compartido de contraseñas y la ausencia de MFA. Exigir un segundo factor de autenticación (como un token temporal en un dispositivo móvil) neutraliza el riesgo de contraseñas compartidas o comprometidas, ya que el atacante (o empleado no autorizado) no poseerá el dispositivo físico necesario para completar el inicio de sesión. Además, al combinar esto con una gestión estricta de privilegios, se mitiga el riesgo de las contraseñas de administrador por defecto, forzando la creación de credenciales fuertes y únicas.
* **Frecuencia de implementación:** El proceso de autenticación de los usuarios debe ocurrir de forma **continua** cada vez que se accede a la red. Las auditorías para verificar qué cuentas están activas y tienen MFA configurado deben realizarse de manera periódica (por ejemplo, mensualmente).

### Recomendación 2: Configuración de Reglas Estrictas de Cortafuegos (Deny-by-Default)
* **Por qué es eficaz:** Soluciona directamente la falta de reglas en los firewalls. Un cortafuegos es eficaz para evitar intrusiones, pero sólo si tiene reglas configuradas para bloquear todo el tráfico no esencial (Deny-by-Default). Al establecer reglas estrictas, se evita que actores maliciosos desde Internet puedan escanear o acceder directamente a servicios internos sensibles, como la base de datos de los clientes.
* **Frecuencia de implementación:** El control del tráfico entrante y saliente por parte del cortafuegos ocurre de forma **continua**. Sin embargo, la revisión técnica de estas reglas y la búsqueda de anomalías debe programarse como una tarea semanal o mensual.

---

## ⚙️ Perspectiva de Operaciones de Seguridad (SecOps)
Para garantizar que estas medidas de endurecimiento no se degraden con el tiempo debido a errores humanos, las auditorías pueden integrarse en flujos de trabajo automatizados. Por ejemplo, se pueden diseñar *workflows* que consulten periódicamente los directorios activos mediante APIs para identificar y alertar sobre cuentas que no tengan MFA activado o reglas de firewall que expongan puertos críticos.
