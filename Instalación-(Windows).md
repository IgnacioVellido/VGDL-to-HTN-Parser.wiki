# Prerrequisitos
## Instalar Java
Es necesario el compilador de java para ANTLR, se requiere la versión 1.6 o una superior.

## Instalar ANTLR
Preferiblemente la versión 4, no se ha probado con otras versiones.

Resumiendo la [guía oficial](https://github.com/antlr/antlr4/blob/master/doc/getting-started.md):
1. Descargar ```antlr-4.7.2-complete.jar``` de la página: https://www.antlr.org/download/
2. Guardar en el directorio para librerías 3rd party de Java (```C:\Program Files\Java\libs``` o ```C:\Javalib``` )
3. Añadir ```antlr-4.7.2-complete.jar``` a CLASSPATH:
    - Desde la línea de comandos: ```SET CLASSPATH=.;C:ProgramFiles\Java\libs\antlr-4.7.1-complete.jar;%CLASSPATH%```
    - En el editor de variables del sistema que proporciona Windows
4. Crear un alias para los comandos de ANTLR Tool y TestRig:
    - Desde la línea de comandos (en el directorio de la variable PATH):
    ```
    java org.antlr.v4.Tool %*
    ```
    ```
    @ECHO OFF
    SET TEST_CURRENT_DIR=%CLASSPATH:.;=%
    if "%TEST_CURRENT_DIR%" == "%CLASSPATH%" ( SET CLASSPATH=.;%CLASSPATH% )
    @ECHO ON
    java org.antlr.v4.gui.TestRig %*
    ```

    - Añadiendo a la variable del sistema PATH:
    ```
    C:\Program Files\Java\libs\
    ```

# Configurando antlr-vgdl
1. Descargar el repositorio
2. Descomprimir
3. Añadir la carpeta descomprimida a la variable CLASSPATH

Para comprobar que funciona, situados con la línea de comandos en esa carpeta, ejecutar:
```
> make.bat buildrun parameter
(Se introduce una línea para parsear, por ejemplo)
funciona=true
(Pulsamos Ctrl+Z para indicar que esa es la entrada al parser)
^Z
(El programa mostrará como salida: (parameter funciona = true) )
```

Para ver los diferentes comandos del make ver la página de la [Wiki](https://github.com/IgnacioVellido/antlr-vgdl/wiki/Make-options)

Para las diferentes opciones de ANTLR, ver la [guía oficial](https://github.com/antlr/antlr4/blob/master/doc/getting-started.md).