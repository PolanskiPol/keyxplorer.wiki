Keyxplorer has been developed with ease-of-use in mind, so most of the stuff needed to set up Keyxplorer and get it going in your project is quite easy and straight-forward.

# Key concepts
## KXMap
A KXMap is a custom resource built for Keyxplorer that contains all the inputs that can be remapped as KXInputs inside an array named "keyxplorer_inputs". You must create your own KXMap for your project, and this KXMap is meant to replace Godot's default "Input Map" inside "Project Settings", meaning that any Input that you want to add must be added inside your KXMap resource.

For convenience, a KXMap resource should be called "kxm_[name].tres", being [name] the name of your KXMap. This is to make your project more organized, but its up to you or your team to use this style or any other.

## KXInput
A KXInput is a custom resource built for Keyxplorer that represents an InputMap and up to 4 inputs linked to said input map, which must be either **Keys from the Keyboard**, **MouseButtons** , **JoypadButtons** or **JoypadMotions**. When remapping an input, you are updating the KXInput and saving it to the KXMap. KXInputs must not be created as resources as they are only used by the plugin and they can lead to some weird remapping behaviours. In addition to the four input slots, each KXInput contains the internal name (input_name) that will be linked to Godot's native input maps, and its external name (show_name), which will be used for UI.

Since KXInputs are imported as regular Godot inputs, the procedure to detect them is the same:
```gdscript

func _input(event : InputEvent) -> void:
    if(event.is_action_pressed("kxi_example")): # KXInput with "kxi_example" input_name
        print("KXInput")

func _process(delta : float) -> void:
    if(Input.is_action_pressed("kxi_example")): # KXInput with "kxi_example" input_name
        print("KXInput")
```

For convenience, a KXInput input_name should be called "kxi_[name]", being [name] the name of your input. The show_name can be either a name directly, or a key in your translation file. Keep in mind that this is a simple recommendation and that it's up to you and your team to choose a naming convention.

## KXTextures
KXTextures is a custom resource built for Keyxplorer that contains custom icons for all available inputs that are not a Keyboard Key. When remapping an input that's either a MouseButton or a JoypadButton, the configured icon will be shown. It is advised to create and configure your own KXTextures resource as the default configuration is meant to be a placeholder. You can set up your KXTextures resource inside an instance of the custom UI class "KXInputList".

## KXInputList
KXInputList is a custom UI class built for Keyxplorer to create a visual representation of your configured KXInputs inside your KXMap resource, and add remapping behaviour out of the box, with the possibility of adding a custom theme to personalize how the UI looks. Simply add a new node of class KXInputList to your UI and you will have the functionality to see and edit the inputs of your game.

If you have made your own KXTextures resource, it must be configured inside an instance of this class.

# Creating remapeable inputs for your game
## Step 1: Create a KXMap resource
The KXMap resource is vital to create remapeable inputs.
1. Right-click in a folder of your project
2. Create New -> Resource...
3. Search for "KXMap"
4. Name your resource and save it

This KXMap resource will be used in the next step.

## Step 2: Set up Keyxplorer
Keyxplorer must be set up to work properly. To do so, you must call the following line before actually using anything from Keyxplorer:
```gdscript
# Game init script that shows up the studio logo and sets up the load files.

func _ready() -> void:
    # First argument is the path to the KXMap that will be used to save and load the input maps.
    # Second argument is to auto-reload to the new input map after each input map change. When left to false, Keyxplorer.save() and Keyxplorer.reload() must be called after remapping an input for it to actually take place.
    Keyxplorer.setup("path/to/kxmap/resource/", false)
    ...
```

## Step 3: Fill your KXMap
A KXMap has to be filled with KXInput resources inside its "keyxplorer_inputs" property.

1. Open your KXMap resource
2. Unfold your "keyxplorer_inputs" property
3. Add a new element
4. Click on "<empty>" -> New KXInput...
5. Click on "KXInput"
6. Configure your KXInput as you would configure a regular Godot input
7. Save your KXInput resource

The filled inputs can be accessed during runtime as regular inputs:
```gdscript

func _input(event : InputEvent) -> void:
    if(event.is_action_pressed("kxi_example")): # KXInput with "kxi_example" input_name
        print("KXInput")

func _process(delta : float) -> void:
    if(Input.is_action_pressed("kxi_example")): # KXInput with "kxi_example" input_name
        print("KXInput")
```

## Step 4: Add a KXInputList UI node
To add remap functionality, simply create a settings scene that has a KXInputList node and you will be able to remap your inputs with no trouble.

1. Open your settings scene
2. Add a KXInputList node
3. Configure the KXInputList to your needs

Voila! Now you have remapeable inputs and a UI to see and handle said remaps.

## (Optional) Step 5: Create custom icons for non-keyboard inputs
Since non-keyboard inputs don't have a property that shows the input, you can configure a KXTextures resource to add custom icons to non-keyboard inputs.

1. Right-click in a folder of your project
2. Create New -> Resource...
3. Search for "KXTextures"
4. Name your resource and save it
5. Open your KXTextures resource
6. All inputs have a default icon, configure the ones that you will use
7. Save your KXTextures resource
8. Open your settings scene
9. Open the KXInputList node
10. Set the "input_textures" property to your KXTextures resource