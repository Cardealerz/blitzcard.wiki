- Ningún echo debe existir fuera de una vista.
- Toda ruta debe estar asociada a un controlador.
- Las rutas del mismo prefijo deben estar agrupadas apropiadamente.
- Toda vista debe extender del layout app. 
- Todas las vistas deben ser Blade. 
- Ninguna vista debe incluir texto quemado, siempre debe usarse Lang.
- Todas las vistas deben mantener un estilo visual consistente.
- Cada push debe ser a su propia rama y debe cumplir el siguiente formato: 

![](https://i.imgur.com/JQ4SjNe.png)
- Todos los programadores deben aprobar un pull Request, pero solo el arquitecto puede realizar un merge.
- Siempre se hará merge primero a la rama staging para probar integración entre todos los cambios, solo llegará a master todo lo que ha sido probado debidamente.