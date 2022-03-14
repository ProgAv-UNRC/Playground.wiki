En la materia vamos a utilizar las siguientes herramientas:

* **GHC** y **Haddock**, el segundo suele estar incluído en la instalación del primero.
* **git**
* **Dafny**

Opcionalmente pueden instalar **OpenSSH**.

## GHC

GCH o _Glasgow Haskell Compiler_ es un compilador e interprete para Haskell, un lenguaje funcional. En un lenguaje funcional solo se tienen funciones y constantes, si bien existen argumentos para las funciones, éstos no pueden cambiar su valor.

Mínimamente se requiere que tengan `ghc` y `ghci` disponibles en su computadora, aunque para ciertos OS puede que instalar un paquete más completo para Haskell sea más fácil.

### Instalación en Linux/Unix

En Linux/Unix deberían poder utilizar el manejador de paquetes por defecto, `apt` o `snap` para distros basadas en _Debian_, `pacman` para distros basadas en _Arch_, entre otros. Por ejemplo, en _Ubuntu_ pueden utilizar:

```
sudo apt install ghc
```

Aunque si quieren la última versión, primero deben agregar el siguiente repositorio (esto es para Ubuntu, si está en otra distro van a tener que buscar el repositorio apropiado):

```
sudo add-apt-repository ppa:hvr/ghc
sudo apt-get update
```

_Nota: este repositorio parece funcionar para versiones de Ubuntu 16-20.xx pero para Ubuntu 21.xx no parece funcionar. De todas formas, el repositorio por defecto que viene en Ubuntu tiene una versión razonablemente actualizada._

### Instalación en Windows

En Windows pueden instalar el siguiente [binario*](https://www.haskell.org/ghc/download_ghc_9_2_2.html#windows64).

_*: deberían usar el primer link_

### Instalación en macOS

En Mac OS X pueden instalar el [binario (Mac OS X 10.7+)](https://www.haskell.org/ghc/download_ghc_9_2_2.html#macosx_x86_64), o pueden utilizar alguno de los siguientes administradores de paquetes como [MacPorts](https://www.macports.org/) o [Homebrew](https://brew.sh/) y luego ver como instalar ghc desde esos administradores. El binario anterior requiere instalar el paquete de herramientas de terminal de [Xcode 4 o Xcode 5](http://developer.apple.com/).

### GHCup (instalador multiplataforma)

[GHCup](https://www.haskell.org/ghcup/#) es un instalador disponible para todas las plataformas anteriores (Windows, Linux, MacOSX, FreeBSD, y WSL2*). Es una buena opción que incluye la posibilidad de instalar GHC, HLS (un server para poder conectar distintos editores para tener características como autocompletado y detección de errores, para esta materia no es necesario), Cabal, y Stack, dos manejadores de dependencias que para esta materia no van a ser necesarios.

## GIT

Git es una herramienta de código abierto para control de versiones, siguiendo un modelo distribuido (al contrario de herramientas como SVN que siguen un modelo cliente-servidor) y descentralizado. Al trabajar con Git se tienen repositorios locales que _pueden_ usar un repositorio remoto para sincronizar los cambios. En general, lo más común es tener algún repositorio remoto, en esta materia vamos a utilizar GitHub como repositorio remoto.

### Instalación en Linux/Unix

En Linux/Unix deberían poder utilizar el manejador de paquetes por defecto, `apt` o `snap` para distros basadas en _Debian_, `pacman` para distros basadas en _Arch_, entre otros. Por ejemplo, en _Ubuntu_ pueden utilizar:

```
sudo apt install git
```

### Instalación en Windows

En Windows pueden seguir las [instrucciones en esta página](https://git-scm.com/download/win); pueden instalar [Git para Windows](https://gitforwindows.org/); y otra opción es usar [SmartGit](https://www.syntevo.com/smartgit/) que es gratis para el ámbito educativo.

### Instalación en macOS

Para Mac OS X pueden seguir las [instrucciones en esta página](https://git-scm.com/download/mac).