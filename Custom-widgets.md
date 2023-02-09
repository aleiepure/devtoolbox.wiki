### Jump to
 - [UtilityTile](#utilitytitle)
 - [SidebarItem](#sidebaritem)
 - [EntryRow](#entryrow)
 - [BinarySelector](#binaryselector)
 - [FileView](#fileview)
 - [DateArea](#datearea)
 - [SpinArea](#spinarea)
 - [TextArea](#textarea)
 - [TextFileArea](#textfilearea)

# UtilityTitle

### Description
Widget used to show a title with a short description of each tool. ~~A button is available to mark the tool as a favorite~~(not implemented yet).\
GtkBuildable interface is provided by the `UtilityTitle` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`title` | Title of the tool. | `string` | `""`
`description` | Description of the tool. | `string` | `""`
`tool-name` | Unique name used to identify the tool. Required. | `string` | `""`

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
~~`added-favorite`~~ | ~~• `source_widget` <br> • `user_data`~~ | ~~Emited when the tool is added to the favotites list.~~ Not implemented.
~~`removed-favorite`~~ | ~~• `source_widget` <br> • `user_data`~~ | ~~Emited when the tool is removed from the favotites list.~~ Not implemented.

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`set_title(title:str)` | Sets the value of the property `title`. | -
`get_title()` | Returns the value of the property `title`. | `string`
`set_description(description:str)` | Sets the value of the property `description`. | -
`get_description()` | Returns the value of the property `description`. | `string`
`set_tool_name(tool_name:str)` | Sets the value of the property `tool-name`. | -
`get_tool_name()` | Returns the value of the property `tool-name` | `string`

[:arrow_up: top](#)


# SidebarItem

### Description
Widget used as a row in the navigation sidebar used to swith between tools in the same category.\
GtkBuildable interface is provided by the `SidebarItem` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`tool-name` | Unique name of the tool associated. | `string` | `""`
`title` | Name to show in the sidebar. | `string` | `""`
`icon-name` | Name of the icon. | `string` | `""`
`tool-tip` | Text to display when hovering over with the cursor. | `string` | `""`

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals). This widgets does not define custom signals.

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_tool_name()` | Returns the value of the property `tool-name`. | `string` | `""`
`get_title()` | Returns the value of the property `title`. | `string` | `""`
`get_icon_name()` | Returns the value of the property `icon name`. | `string` | `""`
`get_tooltip()` | Returns the value of the property `tool-tip` | `string` | `""`

[:arrow_up: top](#)


## EntryRow

### Description
Same as [AdwEntryRow](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.EntryRow.html) with added copy, paste and clear buttons.\
GtkBuildable interface is provided by the `EntryRow` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwEntryRow](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.EntryRow.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`show-clear-btn` | Shows or hides the clear button. | `boolean` | `False`
`show-copy-btn` | Shows or hides the copy button. | `boolean` | `False`
`show-paste-btn` | Shows or hides the paste button. | `boolean` | `False`

### Signals
All the signals inherited from [AdwEntryRow](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.EntryRow.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
`cleared` | • `source_widget` <br> • `user_data` | Emited when the user clicks the clear button.

### Methods
All the signals inherited from [AdwEntryRow](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.EntryRow.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`clear()`| Clears the text from the widget and removes additional css classes. | -

[:arrow_up: top](#)


# BinarySelector

### Description
Widget containing 2 buttons of which one is always selected. Used to make binary selections.\
GtkBuildable interface is provided by the `BinarySelector` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`left-lbl` | Label of the left button. | `string` | `""`
`right-lbl` | Label of the right button. | `string` | `""`
`left-active` | Wheather or not the left button is active. Only one button can be active, setting both `left-active` and `right-active` will enable the last written. | `boolean` | `True`
`right-active` | Wheather or not the right button is active. Only one button can be active, setting both `left-active` and `right-active` will enable the last written. | `boolean` | `False`

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
`toggled` | • `source_widget` <br> • `user_data` | Emited when the user clicks the inactive button.

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_left_btn_active()`| Returns the value of the property `left-active`. | `boolean`
`get_right_btn_active()`| Returns the value of the property `right-active`. | `boolean`
`get_left_btn()`| Returns the left button object. | `GtkButton`
`get_right_btn()`| Returns the right button object. | `GtkButton`

[:arrow_up: top](#)


# FileView

### Description
Widget to show the path and size of a file in a graphical way.\
GtkBuildable interface is provided by the `FileView` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`file-path` | Path of the rapresented file. | `string` | `""`
`file-size` | Size of the rapresented file in a human readable format (i.e. 2GB). | `string` | `""`

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals). This widget does not define custom signals.

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_file_path()` | Returns the value of the property `file_path`. | `string`
`set_file_path(file_path:str)` | Sets the value of the property `file_path`. | -
`get_file_size()` | Returns the value of the property `file_size`. | `string`
`set_file_size(file_size:str)` | Sets the value of the property `file_size`. | -

[:arrow_up: top](#)


# DateArea

### Description
Widget containing a series of [GtkSpinButton](https://docs.gtk.org/gtk4/class.SpinButton.html) to show times and dates. A button to set the current time and date is also provided.\
GtkBuildable interface is provided by the `DateArea` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`name` | Title of the area | `string` | `""`

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
`now-clicked` | • `source_widget` <br> • `user_data` | Emited when the user clicks the now button.
`value-changed` | • `source_widget` <br> • `user_data` | Emited when the user changes one of the [GtkSpinButtons](https://docs.gtk.org/gtk4/class.SpinButton.html).

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_date()` | Returns the time and date currently set in the [GtkSpinButtons](https://docs.gtk.org/gtk4/class.SpinButton.html) as separate pieces. | `(int, int, int, int, int, int)`
`set_date(year:int, month:int, day:int, hours:int, minutes:int, seconds:int)` | Sets the value of the [GtkSpinButtons](https://docs.gtk.org/gtk4/class.SpinButton.html) corresponding on the input given. | -

[:arrow_up: top](#)


# SpinArea

### Description
Widget with a single large [GtkSpinButton](https://docs.gtk.org/gtk4/class.SpinButton.html) used to input numeric values. Buttons to copy and paste as well as a custom action button are provided.\
GtkBuildable interface is provided by the `SpinArea` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`name` | Title of the area. | `string` | `""`
`show-spinner` | Shows or hides the loading spinner next to the buttons. | `boolean` | `False`
`show-copy-btn` | Shows or hides the copy button. | `boolean` | `False`
`show-paste-btn` | Shows or hides the paste button. | `boolean` | `False`
`show-action-btn` | Shows or hides the custom action button. | `boolean` | `False`
`action-btn-name` | Label used as the text for the custom button. | `string` | `""`
`action-btn-tooltip` | Text to display when hovering over the custom action with the cursor. | `string` | `""`

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
`action-clicked` | • `source_widget` <br> • `user_data` | Emited when the user clicks the custom action button.
`value-changed` | • `source_widget` <br> • `user_data` | Emited when the user changes the [GtkSpinButton](https://docs.gtk.org/gtk4/class.SpinButton.html).

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_value()` | Returns the current value of the [GtkSpinButton](https://docs.gtk.org/gtk4/class.SpinButton.html). | `int`
`set_value(value:int)` | Sets the value of the [GtkSpinButton](https://docs.gtk.org/gtk4/class.SpinButton.html). | -

[:arrow_up: top](#)


# TextArea

### Description
Widget with the ability to display and accept text inside a `GtkSourceView`. Buttons to open files, copy, paste and clear are provided and are directly handled by the widget. A customizable action button is also available.\
Text syntax highlighting is possible by setting the property `text-syntax-highlight` and by specifing the language to be used in `text_language_highlight`.\
GtkBuildable interface is provided by the `TextArea` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`name` | Title of the widget. | `string` | `""`
`show-spinner` | Shows or hides the loading spinner next to the buttons. | `boolean` | `False`
`show-clear-btn` | Shows or hides the clear button. | `boolean` | `False`
`show-copy-btn` | Shows or hides the copy button. | `boolean` | `False`
`show-paste-btn` | Shows or hides the paste button. | `boolean` | `False`
`show-open-btn` | Shows or hides the open file button. | `boolean` | `False`
`show-action-btn` | Shows or hides the custom button. | `boolean` | `False`
`action-btn-name` | Label used as the text for the custom button. | `string` | `""`
`text-editable` | Wheather or not the textbox is editable. | `boolean` | `True`
`text-show-line-numbers` | Shows or hides the left gutter with line numbers in the textbox. | `boolean` | `False`
`text-highlight-current-line` | Wheather or not to highlight the line where the cursor is located. | `boolean` | `False`
`text-syntax-highlighting` | Wheather or not to highlight the text acording to the language set in `text-language-highlight`. | `boolean` | `False`
`text-language-highlight` | Language used to syntax highlight the text. | `string` | `""`
`area-height` | Height of the textbox in pixels. | `integer` | `200`
`use-default-text-extensions` | Wheather or not to use the default text extensions as supported ones in the open file dialog. At least one between this or `use-custom-file-extensions` must be enabled for the open file dialog to show any files. | `boolean` | `False`
`use-custom-file-extensions` |  Wheather or not to use custom file extensions in the open file dialog. At least one between this or `use-default-text-extensions` must be enabled for the open file dialog to show any files. | `boolean` | `False`
`custom-file-extensions` | List of file extensions without the leading `.` of the files to show in the open file dialog. As a GtkBuildable, the array items are specified as a newline-separated list: <pre>&lt;property name="custom-file-extensions"&gt;mp3<br>mp4<br>mkv<br>&lt;/property&gt;</pre> | `string array` | -
`loading-label` | Label used for long operations blocking the use of the widget (i.e. File loading). | `string` | `"Opening file..."`
`allow-drag-and-drop` | Whaether or not draging & dropping a file inside the widget opens it. | `boolean` | `True` 

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
`action-clicked` | • `source_widget` <br> • `user_data` | Emited when the user clicks the custom action button.
`text-changed` | • `source_widget` <br> • `user_data` | Emited when the user causes a visible change in the text (i.e. types, pastes, deletes, etc.).
`view-cleared` | • `source_widget` <br> • `user_data` | Emited when the user clicks the clear button.
`text-loaded` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is recognized as text and is finished loading.
`big-file` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is larger than 512 Mb.
`error` | • `source_widget` <br> • `error_string` <br> • `user_data` | Emited when an error occurs inside the widget. The parameter `error_string` contains a description of the problem.

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_text()` | Returns all the text currently present inside the widget. | `string`
`set_text(text:str)` | Sets the text inside the widget. | -
`get_buffer()` | Returns the buffer associated with the widget. | `GtkSourceBuffer`
`add_css_class(css_class_name:str)` | Wrapper around `GtkWidget::add_css_class()` to apply css classes only on the textbox. | -
`remove_css_class(css_class_name:str)` | Wrapper around `GtkWidget::remove_css_class()` to remove css classes only from the textbox. | -
`get_visible_view()`| Returns the name of the current visible view. The only possible values are `text-area` and `loading`. | `string`
`set_visible_view(view_name:str)`| Sets the current visible view. The previous one is saved as `_previous_view`. The only possible values are `text-area` and `loading`. Values other than the ones specified will cause an error. | -
`set_text_language_highlight(language:str)`| Sets the value of the property `text-language-highlight`. | -
`set_loading_visible(enabled:bool, label:str)`| Sets the loading view directly without preserving the past state. The parameter `label` specifies the new label to show (`loading-label`). Use only when a change of the label is necessary, do not use it for normal view switching. | -
`set_spinner_spin(enabled:bool)` | Sets the value of the property `show-spinner` | -
`clear()`| Clears the text from the widget, removes additional css classes and sets the current visible view to `text-area`. | - 

[:arrow_up: top](#)


# TextFileArea

### Description
Widget with the ability to display and accept text inside a `GtkSourceView` or to load a file from the file system. If the file is a supported image, a preview is shown instead of a generic icon.\
Buttons to open files, copy, paste and clear are provided and are directly handled by the widget. A customizable action button is also available.\
Text syntax highlighting is possible by setting the property `text-syntax-highlight` and by specifing the language to be used in `text_language_highlight`.\
GtkBuildable interface is provided by the `TextFileArea` class inside the `<object>` tag.

### Properties
All the properties inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#properties) plus the following:
Name | Description | Type | Default value
-----|-------------|------|--------------
`name` | Title of the widget. | `string` | `""`
`show-spinner` | Shows or hides the loading spinner next to the buttons. | `boolean` | `False`
`show-clear-btn` | Shows or hides the clear button. | `boolean` | `False`
`show-copy-btn` | Shows or hides the copy button. | `boolean` | `False`
`show-paste-btn` | Shows or hides the paste button. | `boolean` | `False`
`show-open-btn` | Shows or hides the open file button. | `boolean` | `False`
`show-save-btn` | Shows or hides the save file button. | `boolean` | `False`
`show-action-btn` | Shows or hides the custom button. | `boolean` | `False`
`action-btn-name` | Label used as the text for the custom button. | `string` | `""`
`text-editable` | Wheather or not the textbox is editable. | `boolean` | `True`
`text-show-line-numbers` | Shows or hides the left gutter with line numbers in the textbox. | `boolean` | `False`
`text-highlight-current-line` | Wheather or not to highlight the line where the cursor is located. | `boolean` | `False`
`text-syntax-highlighting` | Wheather or not to highlight the text acording to the language set in `text-language-highlight`. | `boolean` | `False`
`text-language-highlight` | Language used to syntax highlight the text. | `string` | `""`
`area-height` | Height of the textbox in pixels. | `integer` | `200`
`use-default-text-extensions` | Wheather or not to use the default text extensions as supported ones in the open file dialog. At least one between this, `use-default-image-extensions`, `use-all-file-extensions` or `use-custom-file-extensions` must be enabled for the open file dialog to show any files. | `boolean` | `False`
`use-default-image-extensions` | Wheather or not to use the default image extensions as supported ones in the open file dialog. At least one between this, `use-default-text-extensions`, `use-all-file-extensions` or `use-custom-file-extensions` must be enabled for the open file dialog to show any files. | `boolean` | `False`
`use-all-file-extensions` | Wheather or not to show all files in the open file dialog. At least one between this, `use-default-text-extensions`, `use-default-image-extensions` or `use-custom-file-extensions` must be enabled for the open file dialog to show any files. | `boolean` | `False`
`use-custom-file-extensions` |  Wheather or not to use custom file extensions in the open file dialog. At least one between this, `use-default-text-extensions`, `use-default-image-extensions` or `use-all-file-extensions` must be enabled for the open file dialog to show any files. | `boolean` | `False`
`custom-file-extensions` | List of file extensions without the leading `.` of the files to show in the open file dialog. As a GtkBuildable, the array items are specified as a newline-separated list: <pre>&lt;property name="custom-file-extensions"&gt;mp3<br>mp4<br>mkv<br>&lt;/property&gt;</pre> | `string array` | -
`loading-label` | Label used for long operations blocking the use of the widget (i.e. File loading). | `string` | `"Opening file..."`
`allow-drag-and-drop` | Whaether or not draging & dropping a file inside the widget opens it. | `boolean` | `True` 

### Signals
All the signals inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#signals) plus the following:
Name | Paramenters | Description
-----|-------------|------------
`action-clicked` | • `source_widget` <br> • `user_data` | Emited when the user clicks the custom action button.
`text-changed` | • `source_widget` <br> • `user_data` | Emited when the user causes a visible change in the text (i.e. types, pastes, deletes, etc.).
`view-cleared` | • `source_widget` <br> • `user_data` | Emited when the user clicks the clear button.
`text-loaded` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is recognized as text and is finished loading.
`image-loaded` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is recognized as an image and is finished loading.
`file-loaded` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is not recognized as text or an image and is finished loading as a generic file.
`big-file` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is larger than 512 Mb. If this signal is emited the file is always loaded as a generic one ignoring its content.
`error` | • `source_widget` <br> • `error_string` <br> • `user_data` | Emited when an error occurs inside the widget. The parameter `error_string` contains a description of the problem.

### Methods
All the methods inherited from [AdwBin](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/class.Bin.html#methods) plus the following:
Name | Description | Return type
-----|-------------|------------
`get_text()` | Returns all the text currently present inside the widget. | `string`
`set_text(text:str)` | Sets the text inside the widget. | -
`get_buffer()` | Returns the buffer associated with the widget. | `GtkSourceBuffer`
`set_image(img_bytes:byte[])` | Sets the image shown. | -
`set_opened_file(file_bytes:byte[], file_path:str)` | Sets the opened file and its content | -
`set_opened_file_path(file_path:str)` | Sets the opened file path | -
`get_opened_file_contents()` | Loads in memory all the content of the opened file. Large files might cause hangs or crashes. | `byte[]`
`get_opened_file_path()` | Returns the opened file path | `string`
`get_opened_file_size()` | Returns the opened file size in a human readable format (i.e. 2GB). | `string`
`add_css_class(css_class_name:str)` | Wrapper around `GtkWidget::add_css_class()` to apply css classes only on the content of the area. | -
`remove_css_class(css_class_name:str)` | Wrapper around `GtkWidget::remove_css_class()` to remove css classes only from the content of the area. | -
`get_visible_view()`| Returns the name of the current visible view. The only possible values are `text-area` and `loading`. | `string`
`set_visible_view(view_name:str)`| Sets the current visible view. The previous one is saved as `_previous_view`. The only possible values are `text-area` and `loading`. Values other than the ones specified will cause an error. | -
`set_text_language_highlight(language:str)`| Sets the value of the property `text-language-highlight`. | -
`set_loading_visible(enabled:bool, label:str)`| Sets the loading view directly without preserving the past state. The parameter `label` specifies the new label to show (`loading-label`). Use only when a change of the label is necessary, do not use it for normal view switching. | -
`set_spinner_spin(enabled:bool)` | Sets the value of the property `show-spinner` | -
`clear()`| Clears the text from the widget, removes additional css classes and sets the current visible view to `text-area`. | - 

[:arrow_up: top](#)