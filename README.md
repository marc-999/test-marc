<div align="center">

<img src="assets/banner.svg" alt="Projecte Intermodular · Grupo Madrid" width="100%">

<br><br>

![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-2025-0078D4?style=for-the-badge)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux Mint](https://img.shields.io/badge/Linux_Mint-4C8B1E?style=for-the-badge&logo=linuxmint&logoColor=white)

<sub>
<a href="#sobre-el-proyecto"><b>Sobre el proyecto</b></a> &nbsp;·&nbsp;
<a href="#documento-general"><b>Documento general</b></a> &nbsp;·&nbsp;
<a href="#documentacion"><b>Documentación</b></a> &nbsp;·&nbsp;
<a href="#equipo"><b>Equipo</b></a> &nbsp;·&nbsp;
<a href="#estado"><b>Estado</b></a> &nbsp;·&nbsp;
<a href="#herramientas"><b>Herramientas</b></a>
</sub>

</div>

<img src="assets/divider.svg" width="100%" alt="">

<a name="sobre-el-proyecto"></a>

## <img src="assets/icons/info.svg" width="28" height="28" align="top" alt=""> Sobre el proyecto

> Proyecto intermodular del grupo Madrid (2º ASIX): diseño, despliegue y documentación de la infraestructura de red y servidores de la sede de Madrid.

<table>
<tr>
<td width="33%" valign="top" align="center">
<br>
<img src="assets/icons/card-network.svg" width="64" alt=""><br><br>
<b>Red:</b> switch Cisco de capa 3 segmentado en cuatro VLAN (210, 220, 230 y 299), con acceso de gestión por Telnet y salida a Internet a través del router Cisco.
<br><br>
</td>
<td width="33%" valign="top" align="center">
<br>
<img src="assets/icons/card-cloud.svg" width="64" alt=""><br><br>
<b>Virtualización:</b> hipervisor Proxmox VE sobre un servidor físico, con máquinas virtuales Ubuntu Server y Linux Mint.
<br><br>
</td>
<td width="33%" valign="top" align="center">
<br>
<img src="assets/icons/card-server.svg" width="64" alt=""><br><br>
<b>Servicios:</b> Windows Server 2025 con almacenamiento en cuatro discos y servicio DHCP para la VLAN 210, que reparte puerta de enlace y DNS.
<br><br>
</td>
</tr>
</table>

<a name="documento-general"></a>

## <img src="assets/icons/pdf.svg" width="28" height="28" align="top" alt=""> Documento general

Documento completo de la Fase 1 en PDF, con las Prácticas 2, 3 y 4.

<div align="center">

<a href="Documentacio/FASE_1/Projecte_Intermodular_Fase_1.pdf?raw=true"><img src="assets/btn_pdf.svg" width="380" alt="Descargar Documento general (PDF)"></a>

<sub>Si el botón no funciona, <a href="Documentacio/FASE_1/Projecte_Intermodular_Fase_1.pdf">abre el PDF aquí</a> y pulsa el botón de descarga.</sub>

</div>

<a name="documentacion"></a>

## <img src="assets/icons/docs.svg" width="28" height="28" align="top" alt=""> Documentación

| | Documento | Qué contiene |
|:-:|:--|:--|
| <img src="assets/icons/mini-book.svg" width="26" alt="📘"> | **[Fase 1](Documentacio/FASE_1/FASE_1.md)** | Prácticas 2, 3, 4 y 5: esquema de red, Proxmox VE, VLAN, máquinas virtuales, Windows Server, DHCP y conectividad a Internet |
| <img src="assets/icons/mini-calendar.svg" width="26" alt="🗓️"> | **[Bitácora semanal](Bitacora/Semanal/Bitacora_Semanal.md)** | Objetivos, logros e incidencias del grupo, semana a semana |
| <img src="assets/icons/mini-user.svg" width="26" alt="👤"> | **[Bitácoras personales](Bitacora/Personal/)** | Registro individual de cada integrante |
| <img src="assets/icons/mini-folder.svg" width="26" alt="📁"> | **[Carpeta de Google Drive](https://drive.google.com/drive/folders/1KXfeQd_wecn5S_aBjsynbgepLF8Dm7n8?usp=drive_link)** | Carpeta compartida con los documentos de trabajo |

<a name="equipo"></a>

## <img src="assets/icons/team.svg" width="28" height="28" align="top" alt=""> Equipo

<table>
<tr>
<td align="center" valign="top" width="20%"><br><img src="assets/icons/avatar-Dani_Llorca.svg" width="76" alt=""><br><br><b>Daniel Llorca</b><br><sub>Cabeza del proyecto</sub><br><br><a href="Bitacora/Personal/Dani_Llorca.md"><sub>Bitácora de Daniel</sub></a><br><br></td>
<td align="center" valign="top" width="20%"><br><img src="assets/icons/avatar-Ismael_Cervero.svg" width="76" alt=""><br><br><b>Ismael Cerveró</b><br><sub>Secretario</sub><br><br><a href="Bitacora/Personal/Ismael_Cervero.md"><sub>Bitácora de Ismael</sub></a><br><br></td>
<td align="center" valign="top" width="20%"><br><img src="assets/icons/avatar-Amin_.svg" width="76" alt=""><br><br><b>Amin Boutighmass</b><br><sub>Secretario suplente</sub><br><br><a href="Bitacora/Personal/Amin_.md"><sub>Bitácora de Amin</sub></a><br><br></td>
<td align="center" valign="top" width="20%"><br><img src="assets/icons/avatar-Marc_Sancho.svg" width="76" alt=""><br><br><b>Marc Sancho</b><br><sub>Responsable técnico</sub><br><br><a href="Bitacora/Personal/Marc_Sancho.md"><sub>Bitácora de Marc</sub></a><br><br></td>
<td align="center" valign="top" width="20%"><br><img src="assets/icons/avatar-Javi_Ferri.svg" width="76" alt=""><br><br><b>Javier Ferri</b><br><sub>Responsable técnico suplente</sub><br><br><a href="Bitacora/Personal/Javi_Ferri.md"><sub>Bitácora de Javier</sub></a><br><br></td>
</tr>
</table>

<a name="estado"></a>

## <img src="assets/icons/status.svg" width="28" height="28" align="top" alt=""> Estado

<img src="assets/Fase1_progreso.svg" width="520" alt="Fase 1: 4 de 4 prácticas completadas">

- [x] **Práctica 2.** Proxmox VE, switch Cisco y VLAN
- [x] **Práctica 3.** Ubuntu Server y Linux Mint sobre Proxmox
- [x] **Práctica 4.** Windows Server 2025, servicio DHCP y DHCP Snooping
- [x] **Práctica 5.** Conectividad a Internet: enrutamiento en el switch de capa 3, router y DHCP con puerta de enlace y DNS

<br>

<img src="assets/Fase2_progreso.svg" width="520" alt="Fase 1: 4 de 4 prácticas completadas">

- [x] **Práctica 1.** DNS y réplica de zonas

<a name="herramientas"></a>

## <img src="assets/icons/tools.svg" width="28" height="28" align="top" alt=""> Herramientas

| Uso | Herramienta |
|:--|:--|
| Comunicación | ![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white) |
| Documentación | ![LibreOffice Writer](https://img.shields.io/badge/LibreOffice_Writer-18A303?style=flat-square&logo=libreoffice&logoColor=white) ![Google Docs](https://img.shields.io/badge/Google_Docs-4285F4?style=flat-square&logo=googledocs&logoColor=white) |
| Repositorios | ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Google Drive](https://img.shields.io/badge/Google_Drive-1FA463?style=flat-square&logo=googledrive&logoColor=white) |
| Diagramas y mapas | ![Flowchart.io](https://img.shields.io/badge/Flowchart.io-A6112E?style=flat-square) |
| Gestión del proyecto | ![Trello](https://img.shields.io/badge/Trello-0052CC?style=flat-square&logo=trello&logoColor=white) |

<br>

<div align="center">
<img src="assets/footer.svg" width="100%" alt="">
<sub>Projecte Intermodular · Grupo Madrid</sub>
</div>
