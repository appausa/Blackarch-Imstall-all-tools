# Blackarch-Imstall-all-tools

### Primero descarge strap.sh que contiene todas las herramientas para las arquitecturas x86_64 y AArch64:
```bash
curl -O https://blackarch.org/strap.sh
```
### Luego los permisos para este archivo:
```bash
chmod +x strap.sh
```
### Ejecute como root:
```bash
./strap.sh
```
### Descarga una copia actualizada de la lista maestra de paquetes y sincroniza los paquetes:
```bash
pacman - Syyu
```
### Para ver todas las herramientas disponibles, ejecute;
```bash
pacman - Sgg | grep blackarch | cut -d ’ ’ - f2 | sort -u
```
### Para instalar todas:
```bash
pacman -S blackarch
```
### Para instalar el grupo recon ejecute:
```bash
pacman -S blackarch-recon
```
### Para ver las categorías de blackarch, ejecute:
```bash
pacman - Sg | grep blackarch
```
### Instalación de paquetes desde el código fuente
### Primero, debes instalar Blackman. Si el repositorio de paquetes BlackArch está configurado en tu máquina, puedes instalar Blackman:
```bash
pacman -S blackman
```
### Puedes compilar e instalar Blackman desde el código fuente:
```bash
mkdir blackman
cd blackman
wget https://raw2.github.com/BlackArch/blackarch/master/packages/blackman/PKGBUILD
```
### Asegúrese de que el archivo PKGBUILD no haya sido manipulado maliciosamente.
```bash
makepkg -s
```
### O bien, puede instalar Blackman desde AUR:
```bash
< whatever AUR helper you use > -S blackman
```
# Blackman es muy sencillo de usar, aunque hay varias diferentes a las que normalmente se esperarían de programas como Pacman. A continuación se describe su uso básico.
### Descargar, compilar e instalar paquetes:
```bash
blackman -i <package>
```
### Descarga, compila e instala toda la categoría:
```bash
 blackman -g <group>
```
### Descarga, compila e instala todas las herramientas de BlackArch:
```bash
  blackman -a
```
### Para listar la categoría blackarch
```bash
blackman -l
```
### Para listar las herramientas de la categoría:
```bash
  blackman -p category
```
# Grupos
* blackarch-anti-forensic
* blackarch-backdoor
* blackarch-binary
* blackarch-bluetooth
* blackarch-code-audit
* blackarch-cracker
* blackarch-crypto
* blackarch-database
* blackarch-debugger
* blackarch-decompiler
* blackarch-defensive
* blackarch-disassembler
* blackarch-dos
* blackarch-drone
* blackarch-exploitation
* blackarch-fingerprint
* blackarch-firmware
* blackarch-forensic
* blackarch-fuzzer
* blackarch-hardware
* blackarch-honeypot
* blackarch-keylogger
* blackarch-malware
* blackarch-misc
* blackarch-mobile
* blackarch-networking
* blackarch-nfc
* blackarch-packer
* blackarch-proxy
* blackarch-recon
* blackarch-reversing
* blackarch-scanner
* blackarch-sniffer
* blackarch-social
* blackarch-spoof
* blackarch-threat-model
* blackarch-tunnel
* blackarch-unpacker
* blackarch-voip
* blackarch-webapp
* blackarch-windows
* blackarch-wireless

