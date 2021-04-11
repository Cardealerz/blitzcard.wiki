# Reglas de código
- Ningún echo debe existir fuera de una vista.
- Toda ruta debe estar asociada a un controlador.
- Las rutas del mismo prefijo deben estar agrupadas apropiadamente.
- Toda vista debe extender del layout app. 
- Todas las vistas deben ser Blade. 
- Ninguna vista debe incluir texto quemado, siempre debe usarse Lang.
- Todas las vistas deben mantener un estilo visual consistente.

# Reglas de colaboración
- Cada push debe ser a su propia rama y cada commit debe cumplir el siguiente formato: 
![](https://i.imgur.com/JQ4SjNe.png)
- Cada pull request puede tener al menos un reviewer diferente al arquitecto, sin embargo, será la aprobación del arquitecto la que permitirá hacer el merge.
- Siempre se hará merge primero a la rama staging para probar integración entre todos los cambios, solo llegará a master todo lo que ha sido probado debidamente.