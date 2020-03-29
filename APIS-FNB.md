- `/platosRest GET`
  - Entrada:
    ``` Java
    {
      'rest_nom':String
    }
    ```
  - Salida: 
    ``` Java 
    {
      'nombre_menu': String[],
      'plato_id': int[],
      'num_plato': int[],
      'tipo_plato': String[],
      'nombre_plato': String[],
      'precio_plato': float[]
     }
     ``` 

- `/itemsRest GET`
  - Entrada: 
    ``` Java      
    {
     'rest_nom':String
    }
    ``` 
  - Salida: 
    ``` Java      
    {
     'nombre_menu': String[],
     'item_id': int[],
     'num_plato': int[],
     'tipo_item': String[],
     'nombre_item': String[],
     'precio_item': float[]
    }
    ``` 
- `/infoRest GET`
  - Entrada:
    ``` Java      
    { }
    ``` 
  - Salida: 
    ``` Java      
    {
      'restaurante_id': int[],
      'nombre': String[],
      'hora_apertura': String[];
      'hora_clausura': String[];
     }
     ``` 
   - Donde hora_apertura y hora_clasura siguen el formato LocalTime [ hh:mm ]
- `checkReservRest GET`
  - Entrada: 
    ``` Java      
    {
     'rest_nom': String,
     'capacidad': int
    }
    ``` 
  - Salida: 
    ``` Java      
    {
     'fecha_reserva': String[];
    }
    ``` 
   - 	Donde fecha_reserva sigue el formato LocalDateTime [ yyyy-mm-ddThh:mm:ss ]
- `/nuevoServicio POST` 
  - Entrada:
    ``` Java      
    {
     'servicio_id': int,
     'reserva_id': int,
     'fecha_hora': String,
     'num_clientes': int,
     'tipoUbicacion': int,
     'ubicacion': String,
     'habitaciones_id': int[]
     'platos':String[],
     'items':String[]
    }
    ``` 
  - Salida:
    ``` Java      
    { }
    ``` 
   - Donde:
     - fecha_hora sigue el formato LocalDateTime [ yyyy-mm-ddThh:mm:ss ] 
     - tipoUbicacion: 
       - 1 para hacer una reserva en un restaurante
       - 2 para hacer un pedido a una habitación
     - num_clientes:
       - si tipoUbicacion=1 -> numero de clientes 
       - si tipoUbicacion=2 -> 0
     - ubicacion:
       - si tipoUbicacion=1 -> nombre del restaurante
       - si tipoUbicacion=2 -> numero de habitación
     - habitaciones_id:
       - si tipoUbicacion=1 -> id's/num de las habitaciones de los clientes
       - si tipoUbicacion=2 -> []
     - platos e items: 
       - si tipoUbicacion=1 -> lista vacía en ambos
       - si tipoUbicacion=2 -> lista con los nombres de los platos e items solicitados (si no se ha solicitado de un tipo puede ir vacía su lista)