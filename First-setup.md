**(Since GodotVectorier 1.2's release, the project has a settings panel, use that instead)**

The first thing you want to do after booting GodotVectorier on Godot Editor is search for the ****settings.json**** file.
Then set the ``game_folder`` parameter to your Vector's game folder.

You should have something like
```
{
	"game_folder" : "C:/Program Files (x86)/Steam/steamapps/common/Vector" ,
	"textures_folder" : "res://user/Resource/GameTextures/" ,
	"objects_folder" : "" ,
	"open_vector_after_compile" : false ,
	"snap_coordinates_to_2_decimals" : true
}
```


# How to get my Vector game folder?
Access your Steam library, right-click Vector
Then hover ``Manage > Browse local files`` and click it

<img width="396" height="324" alt="imagem" src="https://github.com/user-attachments/assets/6b50b44e-80c0-4663-b5b4-f4f116f6f8da" />

This should open file explorer at the Vector's game folder location, copy its location.
(If you don't know how, you can simply click the address field at the top and copy.)

<img width="616" height="435" alt="imagem" src="https://github.com/user-attachments/assets/3437c547-05ca-4a86-ab0c-dd2b99acee50" />

**Override all `\` to `/` if you copy from the address field.**