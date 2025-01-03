# Object / Node Management
### set_object_property(obj: String, prop: String, val: Value)
Shorthand for `game.get_node("Objects/" + obj).set(prop, val)`
### get_object_property(obj: String, prop: String)
Shorthand for `return game.get_node("Objects/" + obj).get(prop)`
### get_object(obj: String)
Shorthand for `return game.get_node("Objects/" + obj)`
### get_base_object(obj: String)
Shorthand for `return game.get_node(obj)`
### set_base_property(obj: String, prop: String, val: Value)
Shorthand for `game.get_node(obj).set(prop: String, val)`
### get_base_property(obj: String, prop)
Shorthand for `return game.get_node(obj).get(prop)`
### set_external_property(obj: String, prop: String, val: Value)
Shorthand for `vp.get_node(obj).set(prop, val)`
`vp` = Viewport - This contains the camera, background and game itself.
### get_external_property(obj: String, prop: String)
Shorthand for `return vp.get_node(obj).get(prop)`
`vp` = Viewport - This contains the camera, background and game itself.
### make_object(tag: String, type: Node Type)
Creates a new `type` node within `Game/Objects` with name `tag`.
### add_object(obj: Node)
Shorthand for `game.get_node("Objects").add_child(obj)`
### remove_object(obj: Node)
Shorthand for `game.get_node("Objects").get_node(obj).free()`
### get_asset(name: String, local: Bool)
Returns asset to be used in a property such as `Texture` of `Stream`.
- name: Name of File (Include Extension)
- local: Pulls from Song Directory if local, otherwise pulls from data folder.
### gGet(prop: String)
Shorthand for `return game.get(prop)`. Refer to Game Variables.
### gSet(prop: String, val: Value)
Shorthand for `game.set(prop, val)`. Refer to Game Variables.
#### Supports:
- Textures: png, jpg
- Fonts: ttf, otf
- Audio: ogg
- Shaders: gdshader
# Attributes
### set_attrib(prop: String, val: Value)
Adds an attribute to `game.script_attribs`
### get_attrib(prop: String)
Returns the value for `prop` in `game.script_attribs`
### has_attrib(prop: String)
Checks if `game.script_attribs` has a value for `prop`