# Bienvenido a la wiki de Zetaur.
## ¿Qué es Zetaur?
Zetaur es una aplicación de consola escrita en C#, actualmente hay dos versiones, la versión de .NET Framework y la .NET Core (Esta que estás leyendo). Te preguntarás, ¿qué diferencia hay entre el Framework y el Core? Pues es donde lo puedes ejecutar, el .Net Framework solo puede ser ejecutado en Windows, pero el Core se puede ejecutar en Windows, en Linux y en MacOS.

## ¿Cómo ejecutar el programa? - Windows
Primero tienes que descargar el archivo tar de la versión más reciente [aquí](https://github.com/ZegameusCompanyNetwork/Zetaur/releases), o a través de la linea de comandos:
`wget https://github.com/ZegameusCompanyNetwork/Zetaur/releases/download/v1.0.1.0/Zetaur.zip` donde v1.0.1.0 tiene que ser cambiada por la versión más reciente.
Una vez descargado, descomprime el archivo tar, dentro encontrarás una carpeta llamada ZETAUR, que contiene el ejecutable, dos Dll y un par de archivos `.json`. Estos archivos son necesarios para la ejecución del programa.
Solo con darle doble clic al archivo Ejecutable, `Zetaur.exe`, se ejecutará el programa.

## ¿Cómo ejecutar el programa? - Linux
Descargas el código fuente, lo descomprimes, te diriges al directorio donde se encuentra el archivo `Zetaur.csproj`, luego
escribes en un terminal: `dotnet run Zetaur.csproj -r linux-x64`.

