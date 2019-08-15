## English

## Spanish

Ejecutando desde la línea de comandos:

`> make.bat <opción> <regla a comprobar> <archivo vgdl>`


El archivo `make.bat` cuenta con las siguientes opciones:
- **build**: Compila la gramática y los archivos java.
- **tree**: Ejecuta sin salida con interfaz gráfica.
- **gui**: Ejecuta con salida con interfaz gráfica.
- **tokens**: Muestra los tokens que captura ANTLR.
- **buildtree**: Unión de las opciones _build _y _tree_.
- **buildgui**: Unión de las opciones _build _y _gui_.
- **buildtokens**: Unión de las opciones _build _y _tokens_.

Para parsear un archivo VGDL completo, `<regla a comprobar>` debe ser _basicGame_.