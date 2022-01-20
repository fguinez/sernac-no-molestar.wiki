# ¿Cómo agrego empresas a la lista de bloqueo?

> **Respuesta corta:** Por medio del archivo `empresas.txt`

Esta wiki tiene como finalidad explicar cómo se usa el archivo `empresas.txt`.

Por lo mismo, seguramente llegaste hasta aquí porque obtuviste un mensaje de error similar a este:
```Java
ERROR: Archivo 'empresas.txt' no encontrado. Debes añadir un archivo 'empresas.txt' en el directorio para continuar.
```
Sigue leyendo para saber cóm solucionar el error.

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
- [Todas las empresas](https://github.com/fguinez/sernac-no-molestar/blob/main/empresas.txt) (el archivo más utilizado de todos, contiene una extensa lista de empresas)


## Ya tengo mi archivo listo, ¿qué hago con él?

Para que el programa lo pueda leer, debes posicionar `empresas.txt` en la misma carpeta que la aplicación AutoNoMolestar de la siguiente forma:

![Imagen de una carpeta que contiene el ejecutable AutoNoMolestar y el archivo empresas.txt](https://imgur.com/OzFQp8b.png)

¡Y listo! ya puedes hacer doble click en AutoNoMolestar y disfrutar tu nueva vida sin spam 👌
