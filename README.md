## Guía de Referencia: Introducción a JavaDoc
1. Funcionamiento general del sistema
   Para solucionar los problemas de mantenimiento de código en el equipo, utilizaremos JavaDoc. Esta herramienta ya viene incluida en el JDK (Java Development Kit), por lo que no necesitamos instalar nada extra.

- Su función principal es generar documentación técnica en formato HTML directamente a partir de nuestro código fuente Java. Esto nos permite tener una referencia detallada de la API de nuestras aplicaciones sin tener que escribir documentos externos manualmente.


- El sistema funciona interpretando comentarios especiales que nosotros insertaremos en el propio código. Al procesar estos comentarios, la herramienta crea automáticamente una estructura organizada con nuestras clases, métodos y atributos.

2. Elementos y etiquetas a documentar
   Según la documentación técnica consultada, JavaDoc utiliza etiquetas propias y de HTML para estructurar la información. Debemos centrarnos en documentar los siguientes elementos clave para que la documentación sea útil:


- Clases y Atributos: Deben tener una descripción clara para entender la estructura general.


- Métodos: Es fundamental explicar qué hace cada función.


- Parámetros: Debemos especificar qué datos de entrada requiere cada método.


- Excepciones: Es vital indicar qué errores pueden ocurrir durante la ejecución.