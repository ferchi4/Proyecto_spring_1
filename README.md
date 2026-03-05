# Evaluación de Calidad de Datos: Preparación de Datos de Clientes para Store 1

Este proyecto se enfoca en evaluar y limpiar una muestra de datos de clientes para Store 1. El objetivo es garantizar la consistencia de los datos y prepararlos para análisis futuros, abordando problemas como errores de formato, tipos de datos incorrectos e inconsistencias en la información de los usuarios.

## Objetivo
Evaluar la calidad de los datos de clientes recopilados e implementar las transformaciones necesarias para prepararlos para su posterior análisis.

## 🛠️ Tecnologías Utilizadas
- **Python:** Lenguaje de programación principal para la manipulación de datos.
- **Jupyter Notebook:** Entorno interactivo para la limpieza y transformación de datos paso a paso.

## Pasos Clave
- **Evaluación de Calidad de Datos:** Se identificaron problemas en el conjunto de datos, incluyendo formato inconsistente de nombres (espacios, guiones bajos), tipos de datos incorrectos (float para edad) y etiquetas de categorías en mayúsculas.
- **Preprocesamiento de Datos:**
    - Se estandarizaron los nombres de usuario eliminando espacios extras, reemplazando guiones bajos y separando en nombre y apellido.
    - Se convirtieron las edades de float a integer, con manejo de errores para valores no numéricos.
    - Se ordenó el conjunto de datos por ID de usuario para facilitar el acceso y análisis.
    - Se calculó el gasto total por usuario sumando sus gastos por categoría.
- **Resumen de Datos:** Se crearon cadenas formateadas para resumir información individual de cada usuario y mostrar el número total de clientes registrados.
- **Limpieza Masiva de Datos:** Se aplicaron todas las transformaciones identificadas a una lista de muestra de usuarios, produciendo un dataset limpio y estructurado listo para análisis.

## Resultados
El análisis limpió y preparó exitosamente los datos de clientes mediante:
- Corrección de formatos inconsistentes de nombres y separación en nombre y apellido.
- Conversión de edades al tipo de dato entero apropiado.
- Ordenamiento de usuarios por ID para recuperación eficiente.
- Cálculo del gasto total por usuario.

Estas mejoras garantizan la consistencia y confiabilidad de los datos para futuros análisis de negocio y toma de decisiones.

## Cómo Ejecutar
Clona este repositorio:
(https://github.com/ferchi4/Proyecto_spring_1)
