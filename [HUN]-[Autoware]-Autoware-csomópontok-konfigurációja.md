# Konfiguráció Autoware-ben
Az Autoware esetében a csomópontok a következőképpen konfigurálhatók:
- A szokványos paraméterezéses módon a launch fájlban.
- Megfelelő konfigurációs topikon keresztül (config prefix). Ennek eredeti oka, hogy az egyes csomópontok paraméterei futásidőben a runtime manager-en keresztül állítható legyen.

Sajnos, bizonyos csomópontok nem konfigurálhatók paraméterezéssel, kizárólag topikokon keresztül. Például ilyen a __voxel_grid_filter__ is, az NDT illesztés egy előfeltétele. Így ha launch fájl segítségével indítanánk el, szükséges egy publisher topikot is elindítani a megfelelő topik mellett.

## Példa: Voxel Grid Filter
Először is a __voxel_grid_filter__ elindítása szükséges.

Érdemes a paramétereket egy YAML fájlban tárolni, amiket indításkor kiolvasunk. Például a következő paramétereket szeretnénk beállítani a voxel szűrőnek (a fájlt valahol a package-ben hozzuk létre, például a _param_ mappában):
```yaml
voxel_leaf_size: 2.5
measurement_range: 200.0
```
Ezután a paraméter fájlt beolvashatjuk a topik pulbisherher (a lényeg a _--file=$(find nissan_autoware_launch)/param/voxel_settings.yaml_ argumentum):
```xml
<node pkg="rostopic" type="rostopic" name="config_voxelgrid" args="pub /config/voxel_grid_filter autoware_config_msgs/ConfigVoxelGridFilter --file=$(find nissan_autoware_launch)/param/voxel_settings.yaml"/>
```
Fontos a megfelelő típus és céltopik megadása az argumentumok között. Esetünkben:
- Típus: __autoware_config_msgs/ConfigVoxelGridFilter__
- Topiknév: __/config/voxel_grid_filter__

A teljes launch fájl elérhető itt: https://github.com/szenergy/nissan_leaf_ros/blob/master/nissan_autoware_launch/launch/nissan_voxel_filter.launch

# Paraméterezéssel nem konfigurálható node-ok listája
A következő node-ok csak topikokon keresztül konfigurálható (a lista még nem teljes):
- __voxel_grid_filter__