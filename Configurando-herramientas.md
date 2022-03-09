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

### Instalación en Windows

**UNDER CONSTRUCTION**

### Instalación en macOS

macOS (x86-64)
ghc-9.2.2-x86_64-apple-darwin.tar.xz (170.1 MB)
This is a distribution for Mac OS X, 10.7 or later. The package requires the command line tools package of Xcode 4 or XCode 5 to be installed. You can find Xcode at http://developer.apple.com/.