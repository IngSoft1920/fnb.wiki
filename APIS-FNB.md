- `/platosRest GET`:
  - Entrada:
           
         {

	     'rest_nom':String
         }
  - Salida: 
           
         {

	     'nombre_menu': String[],
	     'plato_id': int[],
	     'num_plato': int[],
	     'tipo_plato': String[],
	     'nombre_plato': String[],
	     'precio_plato': float[]
          }


- `/itemsRest GET`:
  - Entrada: 
           
         {

	     'rest_nom':String
          }
  - Salida: 
           
         {

	     'nombre_menu': String[],
	     'item_id': int[],
	     'num_plato': int[],
	     'tipo_item': String[],
	     'nombre_item': String[],
	     'precio_item': float[]
          }

- `/infoRest GET`:
  - Entrada:
           
         { }
  - Salida: 
           
         {

	     'restaurante_id': int[],
	     'nombre': String[],
	     'hora_apertura': String[];
	     'hora_clausura': String[];
          }
   - Donde hora_apertura y hora_clasura siguen el formato LocalTime [ hh:mm ]
- `checkReservRest GET`:
  - Entrada: 
           
         {

	     'rest_nom': String,
	     'capacidad': int
          }

  - Salida: 
           
         {

	     'fecha_reserva': String[];
          }
   - 	Donde fecha_reserva sigue el formato LocalDateTime [ yyyy-mm-ddThh:mm:ss ]
