1. `List<MesaM> mesasDisp()`
   - Lista con info de las mesas, con el nombre del restaurante al que pertenecen y booleano indicando si esta disponible
   - Donde:
     - _MesaM_={int mesa_id, int num_mesa, int capacidad, _RestauranteM_ restaurante, boolean disponible}
       - _RestauranteM_={String nombre}
2. `Map<String,PlatoM> platosRestMAP(String nombre_rest)`
   - Map [clave: nombre_plato, elem: _PlatoM_] con info de los platos disponible de un restaurante, con el nombre del menu y el precio en dicho menu
   - Donde:
     - _PlatoM_={int plato_id, String tipo, int num_plato, String nombre, _MenuM_ menu, _Plato_menuM_ plato_menu}
       - _MenuM_={String titulo}
       - _Plato_menuM_={float precio}
3. `Map<String,ItemM> itemsRest(String nombre_rest)`
   -  Map [clave: nombre_item, elem: _ItemM_] con info de los items disponible de un restaurante, con el nombre del menu y el precio en dicho menu
   - Donde:
     - _ItemM_={int item_id, String tipo,String nombre, _MenuM_ menu, _Item_menuM_ item_menu}
         - _MenuM_={String titulo}
         - _Item_menuM_={float precio}
4. `List<ComandaM> comandasTareaCocina(int tareaCocina)`
   - Lista con los platos de las comandas asignados a las comandas de una tarea simbólica cocina y la hora de la correspondiente comanda
   - Donde:
     - _Comanda_={int comanda_id, LocalDateTime hora, _PlatoM_ plato}
       - _PlatoM_={int plato_id ,int num_plato, String nombre}
5. `void completarComanda(int comanda_id)`
   - Pone el estado de la comanda dada a completado
6. `ComandaM insertComanda(int mesa_id,String[] platos, String[] items)`
   - Inserta una comanda nueva dado una mesa, los platos y los items pedidos devolviendo el id de la comanda creada
   - Donde:
     - _ComandaM_={int comanda_id}
