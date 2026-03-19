1. Estructura del Repositorio. Debéis crear un repositorio público con el nombre LDM-Tarea-XPath-VuestroNombre. Dentro, la estructura debe ser:
/xml/recursos.xml: El archivo de datos de los 30 registros.
/xml/recursos.xsd: El esquema de validación.
consultas_xpath.xbook: El XPath Notebook con las 4 consultas ejecutadas y su resultado. Si preferís no usar el notebook, podéis entregar un consultas.md con los enunciados y las expresiones XPath bien formateadas.
README.md: Una breve explicación de la práctica.

2. Formato del Notebook. En cada celda de vuestro Notebook, incluid:
Markdown: el enunciado del reto.
Code (XPath): la consulta propiamente dicha funcional.

Reto1
  /bibliotecaTecnica/recurso[categoria='CSS' and disponible='true']/titulo /string()
Reto2
  /bibliotecaTecnica/recurso[@formato != 'PDF']/@id /string()
