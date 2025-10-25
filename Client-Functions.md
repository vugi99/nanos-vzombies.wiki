
### AddNotification(text, time)
* text : text to display
* time (default : 5000) : time in ms

### VZ_ShowHowToPlayFrame(show)
* show : show the how to play frame ?

## Exposed internal stuff, be careful, see Etrika map scripts for an example.
### ResetInteractState() - Resets Interact values and screen text

### RegisterInteractAction(InteractType, CheckNoPower, event_name, check_valid) - Will call a RemoteEvent if Checks are passed (Need to set the good InteractType too)
#### Returns true on success

### VZ_SetInteractingThing(InteractType, InteractThing, text) - Don't forget to ResetInteractState after that !
* InteractType : Used to use the good registered InteractAction
* InteractThing : Passed serverside with InteractAction
* text : Text displayed on screen