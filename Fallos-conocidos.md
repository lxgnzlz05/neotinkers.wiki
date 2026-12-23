# Diferencias y fallos conocidos

## Falta por probar

- Un servidor dedicado con varios jugadores.
- Partidas largas. Los tests automáticos cubren el contenido, las recetas, la fundición, las herramientas, la colocación de bloques y lo que se envía a los jugadores, pero no horas de juego.

## Diferencias con la versión de NeoForge

- **Pestañas del creativo:** se ordenan por id y no tienen buscador propio.
- **Madera de slime:** también se puede picar con hacha, además de con pala.
- **Enderference:** no impide los teletransportes por comando.
- **Dragón del End:** los modificadores que multiplican la experiencia no afectan a la suya.
- **Tanques apilados:** como objeto, se llenan de uno en uno.
- **Energía** de las herramientas: no está disponible para otros mods.
- **Configuración:** los archivos usan el formato `.json5`.
- **Paquetes de datos** hechos para la versión de NeoForge: hay que cambiar sus condiciones a `fabric:load_conditions`.
- **Modificadores de botín** de los paquetes de datos: van en `data/<id>/mantle/loot_modifiers`.
- **Fluidos de otros mods** que no registran textura: no se dibujan.
