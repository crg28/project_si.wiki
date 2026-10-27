# Manual de Estilo de Codificación y Reglas del Proyecto

## Laravel Pint

Este proyecto utiliza **Laravel Pint** como herramienta de formateo automático de código.

### Cómo se usa

Antes de hacer un commit o un Pull Request, cada integrante debe ejecutar Pint desde la raíz del proyecto:

```bash
./vendor/bin/pint
```

Esto revisa todos los archivos PHP del proyecto y corrige automáticamente cualquier desviación del estilo definido por el preset.

Si se quiere formatear un único archivo o carpeta en lugar de todo el proyecto:

```bash
./vendor/bin/pint ruta/del/archivo
```

### Qué corrige automáticamente

- Indentación y espaciado consistente (4 espacios).
- Orden alfabético de las declaraciones `use`.
- Uso de comillas simples donde corresponde.
- Saltos de línea entre métodos y bloques lógicos.
- Eliminación de espacios en blanco innecesarios al final de línea.
- Llaves y paréntesis en la posición estándar de Pint.
