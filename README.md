🧪 1. Endurecimiento de Comunicaciones y Servicios Críticos
🔎 1.a — Análisis con Nmap: detección de EternalBlue

El primer escaneo mostró que la máquina era vulnerable a MS17-010 (EternalBlue), una vulnerabilidad crítica de SMBv1.

Según el archivo Nmap before:

Puerto 445/tcp abierto

Script smb-vuln-ms17-010 detectó la vulnerabilidad

Riesgo: HIGH


nmap before

🛑 1.b — Deshabilitar SMBv1

Luego del endurecimiento, se deshabilitó SMBv1 completamente.

El escaneo Nmap after confirma que la vulnerabilidad desapareció, aunque el puerto sigue abierto:


Nmap after

No aparece el resultado del script MS17-010 → Hardening exitoso.

🔐 1.c — Cambio de puerto RDP

El puerto RDP fue cambiado de 3389 a otro para reducir ataques de fuerza bruta.

Se muestra que:

El registro fue modificado correctamente

Se puede conectar al nuevo puerto


Proyecto Final Hardening 1.0

🩻 2. Análisis de Vulnerabilidades con Nessus
⚙️ 2.a — Instalación y configuración

Nessus se instaló correctamente y se configuró para escanear Windows 7.


Proyecto Final Hardening 1.0

🛰️ 2.b — Ejecución del escaneo inicial

El escaneo reveló:

57 vulnerabilidades críticas

319 altas

81 medias

133 informativas
Extraído del archivo Actualización 7 Pro:


Actualización 7 Pro

📊 2.c — Identificación del Top 10 de vulnerabilidades críticas

Según tu informe, estas fueron las más severas:

MS17-010 – EternalBlue — SMBv1 RCE

BlueKeep (CVE-2019-0708) — RDP RCE

Win32k Elevation — Kernel exploit

CryptoAPI Spoofing

Remote Desktop Gateway RCE

OLE Automation RCE

Windows Media RCE

Task Scheduler PrivEsc

SChannel RCE (CVE-2014-6321)

Kernel EoP múltiples CVEs


Proyecto Final Hardening 1.0

🛠️ 2.d — Actualización completa del sistema

Se instaló una gran cantidad de actualizaciones acumulativas KB, eliminando vulnerabilidades desde 2018 hasta 2021.


Actualización 7 Pro

✔️ 2.e — Resultados después del hardening

Tras actualizar Windows 7:

Se corrigieron todas las vulnerabilidades críticas

EternalBlue ya no aparece

BlueKeep solucionado

Varios exploits de kernel eliminados


Proyecto Final Hardening 1.0

🔐 3. Cifrado del Disco con BitLocker
📸 3.a — Disco C cifrado

Se muestra evidencia del disco duro C completamente cifrado con BitLocker.


Proyecto Final Hardening 1.0

🔐 3.b — Solicitud de contraseña al iniciar

La captura muestra el prompt de BitLocker antes del inicio del sistema.


Proyecto Final Hardening 1.0

Esto protege la máquina contra:

Robo físico

Arranque no autorizado

Lectura del disco sin autenticación

🧹 Conclusión del Proyecto

Este hardening logró:

✔️ Eliminar vulnerabilidades críticas (SMB, RDP, Kernel, CryptoAPI, OLE, SChannel, etc.)
✔️ Aumentar la seguridad de comunicaciones (deshabilitar SMBv1, cambiar RDP)
✔️ Proteger el sistema mediante actualizaciones acumulativas
✔️ Cifrar completamente el disco con BitLocker
✔️ Reducir superficie de ataque y endurecer servicios esenciales

Resultado final:
👉 Windows 7 quedó significativamente más seguro que su configuración original.

👨‍💻 Autor

Alan Israel Lozano Tavarez
