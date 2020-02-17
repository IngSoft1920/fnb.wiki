1. `List<MesaM> mesasDisp()`
   - Lista con info de las mesas, con el nombre del restaurante al que pertenecen y booleano indicando si esta disponible
   - MesaM{nombre_rest, mesa_id, num_mesa, capacidad, disponible, RestauranteM}
   - RestauranteM{nombre}
2. `Map<String,PlatoM> platosRestMAP(String nombre_rest)`
   - Map [clave: nombre_plato, elem: PlatoM] con info de los platos disponible de un restaurante, con el nombre del menu y el precio en dicho menu
   - PlatoM{plato_id, tipo, num_plato, nombre, MenuM , Plato_menuM}
   - MenuM{titulo}
   - Plato_menuM{precio}