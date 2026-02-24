# GUÍA BÁSICA DE MARKDOWN
**Markdown** es un lenguaje de marcado ligero que permite dar formato a textos de manera sencilla. A continuación, se presentan algunas de las comandas más utilizadas.

# 1. Encabezados
Se crean usando el símbolo #. La cantidad de # define el nivel del encabezado:
# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6

# 2. Texto en negrita, cursiva y tachado
Negrita: **Texto en negrita** o __Texto en negrita__
Cursiva: *Texto en cursiva* o _Texto en cursiva_
Tachado: ~~Texto tachado~~

# 3. Listas
##### Listas no ordenadas
Se crean con -, * o +:
- Elemento 1
- Elemento 2
  - Sub-elemento
  - Sub-elemento

##### Listas ordenadas
Se crean con números seguidos de un punto:
1. Primer elemento
2. Segundo elemento
3. Tercer elemento

# 4. Enlaces e imágenes
##### Enlaces
[Texto del enlace al ITB](https://www.itb.cat)

##### Imágenes
![Texto alternativo](https://goo.su/syUXMQ)

# 5. Código en línea y bloques de código
#####  Código en línea (`)
Se usa una comilla invertida 
`: Aquí hay código en línea`

##### Bloques de código (```)
Se usan tres comillas invertidas:
```console.log("Hola, mundo!");```
También se puede especificar el lenguaje para que lo reconozca:
```javascript
function saludo() {
  console.log("Hola, mundo!");
}
```

# 6. Citas (>)
Se usan `>` para crear citas:
> Alicia Vázquez es la profesora de este módulo.
```markdown
> Esta es una cita en Markdown, puesto como bloque de código.
````

# 7. Tablas
| Encabezado 1 | Encabezado 2 | Encabezado 3 |
|-------------|-------------|-------------|
| Dato 1      | Dato 2      | Dato 3      |
| Dato 4      | Dato 5      | Dato 6      |

# 8. Líneas horizontales
Se crean con *** o ___:
___

# 9. Checklist
[ ] Lista