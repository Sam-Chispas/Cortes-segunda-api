**¿Cómo te ayuda Pydantic a crear APIs más robustas?**
Al agregar la especificación de qué se espera en cada sentencia, ademas de hacer la sentencia un poco mas clara de leer, tambien previene errores molestos que se pueden presentar mas adelante, mantiene la linea de funcionalidad esperada, es por es que Pydantic es un gran implemento.

**¿Cómo mejoraron estos conceptos tu API comparada con Semana 1?**
Mejora la legibilidad, el manejo de errores, la robustes del codigo y agiliza el proceso de codificacion haciendolo mas rapido y sencillo.

**¿Que fue lo mas util de esta semana?**
Aprender a agregar robustes al codigo y encontrar formas de manejo de errores y busqueda de componentes.

# Mi API FastAPI - Semana 2

## ¿Qué hace?

API mejorada con validación automática de datos y type hints.

## Nuevos Features (Semana 2)

- ✅ Type hints en todas las funciones
- ✅ Validación automática con Pydantic
- ✅ Endpoint POST para crear datos
- ✅ Parámetros de ruta (ejemplo: /products/{id})
- ✅ Búsqueda con parámetros query

## ¿Cómo ejecutar?

```bash
pip install fastapi pydantic uvicorn
uvicorn main:app --reload
```
