
## Functions
### CreateVZFrame(webui, frame_id, width, height, header_text [, bind_name, main_frame])
* webui : WebUI to spawn the thing in (Use the exported GUI variable from VZ) (the webui need to have the frame_system.js loaded)
* frame_id : unique string
* width : css width as a string ex : 50%
* height : css height as a string
* header_text : text showed at the top of the frame
* bind_name : optional (default : nil), the bind used to open / close the frame
* main_frame : bool, does the frame need to show mouse when opening / will the frame close all the other ones of the same webui when opening.
#### Returns webui

### ShowVZFrame(frame_id, show)
* Does not handle input / mouse changes

### IsVZFrameOpened(frame_id)
#### Returns boolean

### AddVZFrameTab(frame_id, tab_id, tab_name)
#### Returns webui

### ResetVZFrameSaved(frame_id)
* Resets the saved values in the Persistent data

### ClearVZFrameTab(frame_id, tab_id)

### AddTabCheckbox(frame_id, tab_id, item_name, func, checked, saved)
* func : function(checked) end
* checked : default value
* saved : does the value is saved in Persistent data
#### Returns the saved value / passed value

### AddTabTextInput(frame_id, tab_id, item_name, func, placeholder, saved)
* function(text) end
* saved : does the value is saved in Persistent data
#### Returns the saved value / ""

### AddTabSelect(frame_id, tab_id, item_name, func, options, selected_option, saved)
* func : function(selected) end
* options : {"option1", "option2", "option3", ...}
* selected_option : default selected
* saved : does the value is saved in Persistent data
#### Returns the saved value / passed value

### AddTabButton(frame_id, tab_id, item_name, func, button_text)
* func : function() end

### AddTabText(frame_id, tab_id, text, bottom_disabled?)
* bottom_disabled : does the bottom border is disabled ?

### AddTabImage(frame_id, tab_id, image, width, height)
* image : image path (nanos path / relative path from the webui)
* width : css width as a string ex : 50%
* height : css height as a string

### AddTabEmptySpace(frame_id, tab_id, height?, bottom_disabled?)
* height : height of the space (default: 35)
* bottom_disabled : does the bottom border is disabled ?