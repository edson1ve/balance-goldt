# Especificación — Balance GOLDT

## 1. Qué es

Balance GOLDT es el sistema integral de la etapa GOLDT: una capa web pública («Trading Asistido») con portal de clientes y reportes mensuales, APIs públicas de balance y transparencia, un panel de control, y la capa de servicios que alimenta precios y datos al conjunto, integrada con los bots de trading de la etapa Deriv del autor. Resuelve la operación completa de un servicio de trading asistido: captar y atender clientes con reportes periódicos, publicar el estado del sistema con transparencia, y sostener la operación de trading con registro y verificación propios.

## 2. Estado

Sistema **rescatado en 2026-11**: el código es el original del autor, con un único parche de rescate aplicado y verificado en un contenedor desechable — el panel usa rutas relativas al propio proyecto en lugar de las rutas absolutas del entorno local de origen, por lo que la capa web arranca fuera de aquella máquina. Los componentes de trading están construidos sobre la API Legacy de Deriv, deprecada: son archivo evidencial y no se ejecutan contra cuentas reales.

## 3. Arquitectura y componentes

- **Capa web pública:** sitio del servicio, con sus páginas institucionales y legales.
- **Portal de clientes:** acceso por sesiones a la información de cada cliente, con su sistema de reportes mensuales.
- **APIs públicas de solo lectura:** exponen el balance y los datos públicos del sistema sin credenciales.
- **Panel de control:** vista operativa del sistema, alimentada por las APIs y los servicios internos.
- **Módulo de configuración segura:** centraliza las credenciales y el acceso a las cuentas del bróker para el resto de los servicios; es el único punto de contacto con los secretos del sistema.
- **Gestor de la API del bróker:** encapsula la comunicación con Deriv para los servicios que la consumen.
- **Servicios de precios:** obtención de precios de criptomonedas y metales desde varias APIs públicas, sin claves, con consolidación para la capa web.
- **Servicio de balance:** compone el estado del sistema a partir de las fuentes anteriores.
- **Gestor de historial:** publicación del historial de datos del sistema, por diseño sin credenciales.
- **Bots de trading:** los componentes de la etapa Deriv (bot principal y su variante), que leen su credencial exclusivamente del entorno.
- **Módulos de registro:** bitácora avanzada y registro estadístico de la operación.
- **Módulo de reportes:** informes automáticos por correo y reportes mensuales de clientes.
- **Módulo de respaldos:** copia remota programada de los datos del sistema.
- **Módulo de análisis local:** análisis asistido por un modelo de lenguaje ejecutado en local.
- **Librerías cliente integradas:** los clientes del bróker y de mercados que el sistema consume viajan como dependencias del propio proyecto.

Flujo de datos: los servicios de precios y el gestor de la API del bróker alimentan el servicio de balance; las APIs públicas exponen ese estado a la capa web y al panel; el portal sirve a cada cliente su información y sus reportes mensuales; los bots operan y registran su actividad, que se consolida en los módulos de registro y de reportes.

### Lecciones del autor

La experiencia operativa documentada del autor con el bróker —que actúa como contraparte de las operaciones de sus clientes— incluye pérdidas que no respetaban la lógica del sistema, dígitos anómalos y fallos insólitos que no podían auditarse sin herramientas independientes, así como la observación de que la contraparte barre estrategias por lotes. De esa experiencia nace el estándar que atraviesa todo este sistema: construir sistemas **viables y verificables**, no perfectos, porque lo perfecto es imposible; y dotarlos de registro y verificación propios, independientes de la contraparte.

## 4. Stack tecnológico

- **Lenguajes:** PHP, Python, JavaScript, HTML y CSS.
- **Integración:** API del bróker Deriv; APIs públicas de precios de criptomonedas y metales.
- **Reportes:** correo electrónico (SMTP).
- **Respaldo:** transferencia remota de archivos (FTP).
- **Análisis:** modelo de lenguaje ejecutado en local.
- **Configuración:** variables de entorno.

## 5. Capacidades demostradas

- Portal de clientes funcional, con sesiones y sistema de reportes mensuales.
- APIs públicas del balance y del estado del sistema, de solo lectura y sin credenciales.
- Sistema de transparencia: publicación del historial y del estado con datos verificables.
- Servicios de precios multi-fuente (criptomonedas y metales) sin claves de API.
- Capa web que arranca fuera de su entorno local de origen tras el parche de rutas portables, verificado en contenedor.
- Registro estadístico y reportes automáticos de la operación de trading.

## 6. Custodia del código

El código fuente de este proyecto permanece en custodia interna del autor, por contener la historia operativa del sistema. Esta especificación es el registro público del trabajo realizado. El código está disponible para revisión técnica en un contexto profesional, bajo acuerdo entre las partes.

## 7. Créditos y licencia

Desarrollado por Edson Manuel Solorzano Belisario · CriptoInversiones
Autor: https://criptoinversiones.net
Donaciones: https://paypal.me/Edson1usd
Billetera de desarrollador verificada (BABT · BNB Chain): 0x1C59F50EF273f4C940Fd184097C19aDE92433F49

El código de este proyecto se licencia bajo GPLv3 o posterior, conforme al estándar de la casa. Esta especificación se publica bajo los mismos términos de atribución: puede citarse, enlazarse y reproducirse reconociendo la autoría de Edson Manuel Solorzano Belisario · CriptoInversiones.
