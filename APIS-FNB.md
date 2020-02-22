- `/platosRest/GET`:
  - Entrada:{ 'rest_nom':String }
  - Salida: 
           
         {

	     'nombre_menu': String[],
	     'plato_id': int[],
	     'num_plato': int[],
	     'tipo_plato': String[],
	     'nombre_plato': String[],
	     'precio_plato': float[]
           }


- `/itemsRest/GET`:
  - Entrada:{ 'rest_nom':String }
  - Salida: 
           
         {

	     'nombre_menu': String[],
	     'item_id': int[],
	     'num_plato': int[],
	     'tipo_item': String[],
	     'nombre_item': String[],
	     'precio_item': float[]
           }


SELECT  m.titulo AS nombre_menu, i.item_id AS item_id,"
							+ " i.tipo AS tipo_item, i.nombre AS nombre_item, im.precio as precio_item"