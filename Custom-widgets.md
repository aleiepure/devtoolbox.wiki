# TextArea

### Description

Widget with the ability to display and accept text inside a `GtkSourceView`. It provides buttons to open files, copy, paste and clear the text directly handled by the widget and one customizable action accessed through the `action-clicked` signal.\
Syntax highlighting is available by setting the property `text-syntax-highlight` and by specifing the language to be used in `text_language_highlight`.
GtkBuildable interface is provided by the `TextArea` class inside `<object>`.

### Properties

Name | Description | Type | Default value
-----|-------------|------|--------------
`name` | Label used as the title of the widget | `string` | `""`
`show-spinner` | Shows or hides the loading spinner next to the buttons | `boolean` | `False`
`show-clear-btn` | Shows or hides the clear button | `boolean` | `False`
`show-copy-btn` | Shows or hides the copy button | `boolean` | `False`
`show-paste-btn` | Shows or hides the paste button | `boolean` | `False`
`show-open-btn` | Shows or hides the open file button | `boolean` | `False`
`show-action-btn` | Shows or hides the custom button | `boolean` | `False`
`action-name` | Label used as the text for the custom button | `string` | `""`
`text-editable` | Wheather or not the textbox is editable or not | `boolean` | `True`
`text-show-line-numbers` | Shows or hides the left gutter with line numbers in the textbox | `boolean` | `False`
`text-highlight-current-line` | Wheather or not to highlight the line where the cursor is located | `boolean` | `False`
`text-syntax-highlighting` | Wheather or not to highlight text acording to the language set in `text-language-highlight` | `boolean` | `False`
`text-language-highlight` | Language used to syntax highlight the text | `string` | `""`
`area-height` | Height of the textbox | `integer` | `200`
`use-default-text-extensions` | Wheather or not to use the default text extensions in the open file dialog. At least one between this or `use-custom-file-extensions` must be enabled for the open file dialog to show files | `boolean` | `False`
`use-custom-file-extensions` |  Wheather or not to use custom file extensions in the open file dialog. At least one between this or `use-default-text-extensions` must be enabled for the open file dialog to show files | `boolean` | `False`
`custom-file-extensions` | List of file extensions without the leading `.` of the files to show in the open file dialog. As a GtkBuildable, the array items are specified as a newline-separated list: <pre>&lt;property name="custom-file-extensions"&gt;mp3<br>mp4<br>mkv<br>&lt;/property&gt;</pre> | `string array` | -
`loading-label` | Label used for long operations blocking the use of the widget (i.e. File loading) | `string` | `"Opening file..."`
`allow-drag-and-drop` | Whaether or not draging & dropping a file inside the widget opens the file | `boolean` | `True` 

### Signals 

Name | Paramenters | Description
-----|-------------|------------
`action-clicked` | • `source_widget` <br> • `user_data` | Emited when the user clicks the custom action button
`text-changed` | • `source_widget` <br> • `user_data` | Emited when the user causes a visible change in the text (i.e. types, pastes, deletes, etc.)
`view-cleared` | • `source_widget` <br> • `user_data` | Emited when the user clicks the clear button
`text-loaded` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is recognized as text and is finished loading
`big-file` | • `source_widget` <br> • `user_data` | Emited when the file chosen in the open file dialog is larger than 512 Mb.
`error` | • `source_widget` <br> • `error_string` <br> • `user_data` | Emited when an error occurs inside the widget. `error_string` contains a description of the problem

### Methods

Name | Description | Return type
-----|-------------|------------
`get_text()` | Returns all the text currently present inside the widget. | `string`
`set_text(text:str)` | Sets the text inside the widget. | -
`get_buffer()` | Returns the buffer associated with the widget. | `GtkSourceBuffer`
`add_css_class(css_class_name:str)` | Wrapper around `GtkWidget::add_css_class()` to apply css classes to the widget. | -
`remove_css_class(css_class_name:str)` | Wrapper around `GtkWidget::remove_css_class()` to remove css classes from the widget. | -
`get_visible_view()`| Returns the name of the current visible view. Possible values are `text-area` and `loading`. | `string`
`set_visible_view(view_name:str)`| Sets the current visible view. The previous one is saved as `_previous_view`. Possible values are `text-area` and `loading`. Values other than the ones specified will cause an error. | -
`set_text_language_highlight(language:str)`| Sets the language used for syntax highlighting in the widget. | -
`set_loading_visible(enabled:bool, label:str)`| Sets the loading view directly without preserving the past state. `label` specifies the new label to show. Use this only to change the label, do not use it for normal switching. | -
`set_spinner_spin(enabled:bool)` | Shows or hides the spinner next to the buttons | -
`clear()`| Clears the text from the widget, removes additional css classes and sets the current visible view to `text-area`. | - 