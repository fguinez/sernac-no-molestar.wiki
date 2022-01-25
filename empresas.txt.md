# ¿Cómo agrego empresas a la lista de bloqueo?

> **Respuesta corta:** Por medio del archivo `empresas.txt`

Esta wiki tiene como finalidad explicar cómo se usa el archivo `empresas.txt`.

Por lo mismo, seguramente llegaste hasta aquí porque obtuviste un mensaje de error similar a este:
```Java
ERROR: Archivo 'empresas.txt' no encontrado. Debes añadir un archivo 'empresas.txt' en el directorio para continuar.
```
Sigue leyendo para saber cómo solucionar el error.

## ¿Qué es el archivo empresas.txt?

Simplemente es un archivo de texto plano que AutoNoMolestar lee para identificar qué empresas deseas bloquear. Esto implica que puedes editar el archivo en el Bloc de Notas o en tu editor de código favorito.

## ¿Cómo se estructura empresas.txt?

En principio, el archivo contiene un nombre de empresa por línea. Sin embargo, el programa ignorará todas las líneas que comiencen con `#` o estén vacías, por lo que puedes aprovechar esto para ordenar un poco el documento.

De preferencia, los nombres de las empresas deben ser exáctamente los mismos que aparecen en la herramienta No Molestar del Sernac. El programa escribe el nombre indicado en una determinada línea y selecciona la primera recomendación que retorna la página, por lo que usar nombres ambíguos puede llevar a bloqueos no deseados.

Por lo tanto, un ejemplo de `empresas.txt` que busca bloquear a `EMPRESA_SPAM_1`, `EMPRESA_SPAM_2` y `EMPRESA_SPAM_3` podría ser:
```
## filename: empresas.txt
## Posiciona este archivo en la misma carpeta que la aplicación AutoNoMolestar
## Lista realizada por JuanitoPerez
# Empresas que me llaman mucho
EMPRESA_SPAM_1
EMPRESA_SPAM_2

# Empresa que me podría empezar a llamar mucho
EMPRESA_SPAM_3
```

### Archivos prefabricados

En la mayoría de los casos, seguramente no necesitarás algo demasiado específico, por lo que puedes descargar un archivo `empresas.txt` realizado por otra persona:
- [Empresas más comunes](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-seleccion.txt) (el archivo más utilizado de todos, contiene una selección de las empresas y rubros más relacionados con el spam)
- [Telecomuncaciones](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-telecomunicaciones.txt)
- [Bancos](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-bancos.txt)
- [Educación Superior](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-educacion-superior.txt) (Preuniversitarios, Universidades, Institutos Profesionales y Centros de Formación Técnica)
- [Retail](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-retail.txt)
- [Salud](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-salud.txt) (Isapres, Hospitales, Clínicas, Farmacias)
- [Seguros](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-seguros.txt)
- [Supermercados](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-supermercados.txt)
- [Todas las empresas](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas/empresas-all.txt) (37.386 empresas, demora varias horas en completar el bloqueo)


Encuentra la lista completa de archivos [aquí](https://github.com/fguinez/sernac-no-molestar/tree/main/empresas).


## ¿Puedo personalizar el nombre del archivo?

Si! La forma correcta de hacerlo es añadiendo una variable `ARCHIVO_EMPRESAS` con el nombre de tu archivo en `data.txt`. Así un ejemplo de archivo `data.txt` que personaliza el nombre del archivo de empresas a `mi_lista_personal_de_empresas.txt` es:
```
RUT=123456780
TELEFONO=+56912345678
ARCHIVO_EMPRESAS=mi_lista_personal_de_empresas.txt
```

## Ya tengo mi archivo listo, ¿cómo lo ingreso al programa?

Para que el programa lo pueda leer, debes posicionar tu archivo en la misma carpeta que la aplicación AutoNoMolestar de la siguiente forma:

![Imagen de una carpeta que contiene el ejecutable AutoNoMolestar y el archivo empresas.txt](https://imgur.com/OzFQp8b.png)

En caso de que tengas varios archivos de empresa en la carpeta, el programa elegirá el archivo a utilizar con este orden de prioridad:
1. Primero, intentará abrir el archivo indicado en la variable `ARCHIVO_EMPRESAS` de `data.txt` (en caso de existir).
2. Si eso no funciona, buscará un archivo de nombre `empresas.txt`.
3. Finalmente, si ninguna de las opciones anteriores prosperó, el programa abrirá aleatoriamente alguno de los archivos presentes de nombre `empresas-[algo].txt`

Teniendo esto presente, ¡listo! ya puedes hacer doble click en AutoNoMolestar y disfrutar tu nueva vida sin spam 👌
