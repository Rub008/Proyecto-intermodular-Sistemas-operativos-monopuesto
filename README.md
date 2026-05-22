# Proyecto-intermodular-Sistemas-operativos-monopuesto
#  Módulo: Sistemas Operativos Monopuesto (0222)
## Proyecto Intermodular - Clínica "Movimiento Salud"

**Autor:** Rubén Aznar España | **Fecha:** 13/05/2026 | **Curso:** SMR1 (Prometeo)

---

##  Descripción del Proyecto
Despliegue y configuración del sistema operativo base para los **8 puestos informáticos** de la clínica (2 de Recepción y 6 de Consulta), garantizando un entorno corporativo estable, óptimo y seguro.

##  1. Sistema Operativo y Justificación
Se ha seleccionado **Windows 11 Pro (64-bit)** por:
* **Compatibilidad:** Soporte nativo para el software de gestión clínica (*OpenDental, FisioAdmin*).
* **Administración:** Permite la gestión local avanzada mediante Directivas de Grupo (GPO).
* **Seguridad (RGPD):** Cumple con los estándares de protección de datos médicos gracias a herramientas como *BitLocker*.

##  2. Instalación y Entorno Virtual
Se implementó una máquina virtual maqueta en **Oracle VirtualBox** con la siguiente configuración:
* **Hardware:** 4 GB RAM, 2 vCPUs y 64 GB de disco dinámico (VDI).
* **Proceso:** Instalación limpia desde ISO oficial, particionado en sistema de archivos **NTFS**, omisión de cuenta Microsoft (OOBE) e instalación de *Guest Additions*.

##  3. Configuración y Usuarios
* **Identificación:** Nombres de equipo estructurados por rol (Ej: `PC-RECEPCION-01`, `PC-CONSULTA-03`).
* **Región:** Configuración en España (idioma, teclado y moneda €).
* **Horas Activas:** Ajustadas manualmente de **08:00 a 20:00** (horario comercial) para evitar reinicios por actualizaciones durante las consultas.
* **Usuarios:** * `AdminFisio` (Administrador protegido para mantenimiento técnico).
  * `UserClinica` (Usuario estándar sin privilegios para el uso diario del personal).

##  4. Software Inventariado
* **Google Chrome:** Navegador web para gestión y correo.
* **LibreOffice:** Suite ofimática libre para informes y consentimientos.
* **OpenDental:** Software principal de gestión de pacientes e historiales clínicos.
* **SumatraPDF:** Lector de PDFs ultraligero para radiografías e informes.
* **WhatsApp Desktop:** Exclusivo en recepción para confirmación de citas.

##  5. Seguridad Aplicada
* **Protección:** Activación permanente de **Windows Defender** y Firewall del sistema.
* **Puertos:** Bloqueo general de red. Solo se permite el **Puerto 445** (impresora local) y el **Puerto 3389** (RDP/Escritorio Remoto) queda cerrado, habilitándose únicamente bajo demanda técnica.
* **Respaldo:** Configuración de copias de seguridad automáticas (Backup diario) de la carpeta crítica `C:\Documentos` hacia una unidad externa para proteger el negocio contra Ransomware.

---
 **Documento completo con evidencias en:** `docs/sistemas-operativos/Documentacion_Sistemas.pdf`
