# Autoware NDT lokalizáció (Nissan Leaf)
Az NDT egy illesztési eljárás, ami egy referencia pontfelhőhöz igazítja az aktuálisan mérhető pontfelhőt, aminek eredménye egy homogén transzformáció.

Esetünkben Nissan Leaf járművön a következő lépésekre van szükség a lokalizáció előállításához:
1. Pontfelhő egyesítése
1. Meglévő pontfelhő alapján referencia pontfelhő előállítása (ndt_mapping). Ez előállhat akár egy ROSBAG fájl alapján is.
1. Referencia pontfelhő felhasználása transzformáció illesztésére futásidőben.
1. Szűrés Kálmán szűrő segítségével.

Megjegyzendő, hogy a transzformációs fa, másképp fog alakulni ebben az esetben:
- A szenzorok statikus transzformációi maradnak a korábban megszokott módon.
- A __map__ koordinátapont jelöli az UTM koordinátarendszerben az elhelyezkedést.
- A __map->base_link__ transzformációt a választott lokalizációs eljárás, esetünkben az NDT matching vagy a Kálmán-szűrő fogja előállítani.
- A GPS direkt szenzoros forrás, tehát ebből nem célszerű a base_link transzformációt levezetni (bármennyire is pontos, mint például Novatel). A GPS szenzor egy külön transzformációt a __map->gps__ transzformációt fogja előállítani.
- A __current_pose__ topik vagy az NDT, vagy a Kálmán-szűrő kimenete. A GNSS kimenete a _gnss_pose_.

## Pontfelhők egyesítése
Cél a két Ouster LIDAR pontfelhőjének egyesítése, ami a következő topikokat takarja:
- /left_os1/os1_cloud_node/points 
- /right_os1/os1_cloud_node/points

A választott __localizer_frame__: _base_link_

A launch fájl, ami elindítja a konkatenálást runtime manager használata nélkül:
```bash
roslaunch nissan_autoware_launch points_concat_all.launch
```

# Voxel szűrés
A két LIDAR hatalmas adatmennyiségben állít elő adatot, ami nem feltétlenül szükséges egy transzformáció előállításához. Esetünkben a következő paraméterezése a szűrésnek megfelelő az NDT működtetéséhez:
- Voxel levél méret: 1.5 
  - 3.15 és 4.15 is tesztelve lett, ezek kicsit pontatlanabb eredményt adnak.

A szűrt pontfelhő a __filtered_points__ topikon elérhető.

A launch fájl, ami elindítja a konkatenálást runtime manager használata nélkül:
```bash
roslaunch nissan_autoware_launch nissan_voxel_filter.launch
```

# NDT lokalizáció
RUntime manager segítségével indítsuk el az __ndt_matching__ programot:
- Iterációk száma: 40
- Odometria segítségével stabilizálható a becslés (_Use odometry_ checkbox). Ez olyankor probléma, ha olyan helyen vezetünk, ahol a LIDAR alacson intenzitású mértékeket mér (pl. üvegfalak). A bemeneti sebesség előállítható saját odometria, vagy a __can2odom__ Autoware node segítségével.

Ellenőrizzük az _ndt_pose_ topik kimenetét! Ha közel a GPS-hez hasonló értéket kapunk, rendben vagyunk!

Ellenőrzés a __pose_eval.py__ script segítségével (NDT és Kálmán-szűrő által előállított póz is ellenőrizhető).

# Összegzés
Launch fájlok kezeléséhez a következő repót kezeljük: https://github.com/szenergy/nissan_leaf_ros

A wiki oldalt @umiklos mérései alapján, @kyberszittya állította össze.

Utolsó módosítás: 2020.05.20