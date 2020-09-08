# Bienvenido a la wiki de Zetaur.
## ¿Qué es Zetaur?
Zetaur es una aplicación de consola escrita en C#, actualmente hay dos versiones, la versión de .NET Framework y la .NET Core (Esta que estás leyendo). Te preguntarás, ¿qué diferencia hay entre el Framework y el Core? Pues es donde lo puedes ejecutar, el .Net Framework solo puede ser ejecutado en Windows, pero el Core se puede ejecutar en Windows, en Linux y en MacOS.

## ¿Cómo ejecutar el programa? - Windows
Primero tienes que descargar el archivo tar de la versión más reciente [aquí](https://github.com/ZegameusCompanyNetwork/Zetaur/releases), o a través de la linea de comandos:

`wget https://github.com/ZegameusCompanyNetwork/Zetaur/releases/download/v1.0.1.11/win-x64.zip` donde v1.0.1.11 tiene que ser cambiada por la versión más reciente.
Una vez descargado, descomprime el archivo zip. Dirígete a la carpeta donde lo has descomprimido y encontrarás el ejecutable `Zetaur.exe`

## ¿Cómo ejecutar el programa? - Linux
### Forma 1:
* Descargas el archivo linux-x64.zip con el siguiente comando:
`wget https://github.com/ZegameusCompanyNetwork/Zetaur/releases/download/v1.0.1.11/linux-x64.zip`
* Después descomprimes el archivo con: `unzip linux-x64.zip -d ./Zetaur/` (con la opción -d, eliges la carpeta donde descomprimir el archivo).
* Una vez descomprimido te diriges a la carpeta y utilizas `dotnet run Zetaur.dll`
### Forma 2:
* Descargas el código fuente del proyecto
* Ejecutas: `dotnet build -r linux-x64`

