Acciones del sistema: 
- Búsqueda y detalle de productos
- Guardar productos en catálogo
- Agregar a despensa
- Consultar alerta de vencimiento
- Configurar perfil del usuario

Diagrama de clases:
 
Reglas de negocio: 
-  Un producto interno se identifica de manera única por su código de barras externo cuando dicho 
código existe.
- Una preferencia o alerta no equivale a un diagnóstico. La aplicación debe mostrar un aviso visible 
sobre esta limitación
- Los productos consumidos no se eliminan automáticamente: deben poder conservarse como 
historial o eliminarse explícitamente, según la decisión documentada del equipo. 
- Cada ítem de despensa pertenece a un único usuario. Ningún usuario estándar puede leer o 
modificar ítems, alertas o notas de otro usuario