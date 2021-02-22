# How to Create an "Area"
What are areas? Think of them as the configuration for maps. An area file will contain the name of the map, its size (cols, rows), etc. In order to access a map, there must be an "area" file created for it.

## Getting Started
### Accessing the Mapping Tool
1. After building the full project navigate to the following location: ./Staging/Utils/MappingTool
2. Open Hades.MappingTool.exe
### Accessing the Map Editor
1. Navigate to the following location: ./tools/MapEditor
2. Open MapEditor.exe
3. Select the folder icon (next to the X icon) and select your Darkages directory (./game/)
4. Another way to quickly access the Map Editor is by clicking the "Open Map Editor" button on the right hand side of the Mapping Tool.

## Area File Structure

* `"FilePath": "..\\..\\database\\server\\maps\\lod1007.map"` The "FilePath" is the path to the map file relative to where your Lorule.GameServer.exe is located.
* `"Cols": 12` This is the width of the map.
* `"ContentName": "Tutorial"` This is used for the file name of your area.json file.
* `"Flags": 106240` **UPDATE AT LATER POINT**
* `"Id": 1007` Map Id, also referenced in the map file name such as "lod1007.map"
* `"Music": 2` Music Id, no currently known list of music files and their IDs exist that I know of.
* `"Name": "Temple of Choosing"` The name of the Area (map). This will show in game when a user navigates to this Area (map).
* `"Rows": 12` The height of the map.
* `"Blocks": []` **UPDATE AT LATER POINT**
* `"ScriptKey": null` **UPDATE AT LATER POINT**
* `"ID": 3006` Map Id, also referenced in the map file name such as "lod1007.map"

## Creating a New Area
### Things you need going in:
1. Map ID you wish to create an area for
2. The Width and Height of the map

### Step-by-step Area Creation
1. Ensure you have the Mapping Tool open
2. Select "Browse for .map" button
3. Navigate to ./database/server/maps
4. Select the map you wish to create an area
5. Insert the Width (found in Map Editor)
6. Insert the Height (found in Map Editor)
7. Insert the Map ID into the section "What is the Map's ID?"
8. Insert the Music ID into the "What Music ID?" (not required)
9. Ignore the "Navigation" section for now (Map Warp and World Map selections)
10. Insert the desired name of the map in "What's the name of this new map?"
11. Insert the desired content name into "Content Name? (friendly file name)" (no required)
12. Click "Compile New Map"
13. Click "Ok" on the pop up confirming the Area has been created.

Congratulations! You just created your first Area for your Darkages Private Server! Check out how to create warps in the next guide.
