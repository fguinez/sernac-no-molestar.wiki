La incorporación de este archivo es totalmente opcional, tiene como única finalidad permitir una automatización completa del proceso de bloqueo y ayudarte a cambiar ciertos parámetros.


## ¿Qué es el archivo data.txt?
Es un archivo de texto plano que, al posicionarlo en la misma carpeta que el programa, te permite definir ciertas variables a considerar en la ejecución del bloqueo. Para los usuarios más avanzados, `data.txt` se comporta igual a un archivo de variables de entorno `.ENV`.


## ¿Cómo se estructura data.txt?

El archivo puede contener las siguiente variables:
- `RUT`: Tu rut. No importa demasiado el formato, este dato es ingresado directamente en el formulario de inicio de sesión del Sernac, el cual lo ajusta para que siempre quede en formato _12.345.678-9_. En general, debería funcionar ingresando tu rut de las formas _123456789_ o _12345678-9_.
- `CLAVE_UNICA`: Tu clave única. Este dato es ingresado directamente en el formulario de inicio de sesión del Sernac y luego es inmediatamente borrado de la memoria RAM. Es importante recordar que este es un archivo de texto plano, por lo que podrías preferir no entregar esta información aquí; en ese caso el programa te pedirá rellenar manualmente tu clave única directamente en el formulario del Sernac.
- `TELEFONO`: El número de teléfono celular al cual quieres que ya no le llegue spam. Debe estar en formato +56912345678. Si no lo ingresas en el archivo, el programa te pedirá ingresarlo en la [terminal](https://es.wikipedia.org/wiki/Terminal_(inform%C3%A1tica)) luego de iniciar sesión.
- `ARCHIVO_EMPRESA`: El nombre del [archivo de empresas](https://github.com/fguinez/sernac-no-molestar/wiki/empresas.txt) a utilizar. Si no ingresas esta variable, el programa buscará automáticamente ciertos nombres de archivo predefinidos, tal como e indica [aquí](https://github.com/fguinez/sernac-no-molestar/wiki/empresas.txt#ya-tengo-mi-archivo-listo-c%C3%B3mo-lo-ingreso-al-programa).

Así, un archivo `data.txt` que detalle todas las variables se vería así:
```
RUT=[Tu RUT en formato 123456780]
CLAVE_UNICA=[Tu clave unica]
TELEFONO=[Tu número de celular en formato +56912345678]
ARCHIVO_EMPRESA=[Nombre del archivo empresa]
```

Otro ejemplo de archivo válido, pero que no detalla todas las variables es:
```
RUT=123456780
TELEFONO=+56912345678
```

## ¿Es seguro incluir mi clave única en el archivo?

La respuesta a esta pregunta dependerá de tu caso particular.

En primer lugar, este programa no recolecta información de ningún tipo e intenta mantener la clave única el menor tiempo posible en la memoria RAM. Puedes verificar esto revisando el código fuente en este mismo repositorio.

Sin embargo, si no estás utilizando un computador personal puede que otra persona acceda a tu archivo `data.txt` y lea tu clave única. Así mismo, si tienes _malware_ de terceros instalado en tu equipo, tu información corre peligro de quedar expuesta.

Por lo tanto, si tu equipo es personal y estás seguro que no está infectado con _malware_, no debería existir ningún problema en incluir tu clave única en el archivo. El programa lee la información en `data.txt` y la ingresa en la página del Servel tal como si lo estuvieras haciendo tu manualmente.

Por el contrario, si compartes el equipo con otras personas o tienes sospechas de que pueda haber un programa malisioso en tu equipo, es preferible no incluir tu clave única en _data.txt_ e ingresar manualmente esta información cuando el programa cargue el menú de inicio de sesión.

## ¿Puedo personalizar el nombre del archivo?
No puedes personalizar el nombre de este archivo. El programa está pensado para buscar variables en el archivo `data.txt` que se encuentra en la misma carpeta que el ejecutable y si no lo encuentra, asume que ninguna variable fue ingresada.
