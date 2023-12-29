## Widgets, UI controls
> [!NOTE]
>GUI/UI (ang. graphical user interface) is a collection of different widgets. Widgets are the basis of every modern program. On this page you will find detailed information about testTK widgets.

## tesWidgetBox
> tesWidgetBox is a box, a container for creating custom widgets. It is a good widget for creating application menus.

 **:triangular_flag_on_post: _widget options_**

| Parameter | Type | Description |
| ------------- |-| ------------- |
| title  | str | a simple text, short description. |
| width / height  | int | standard, basic widget size. |
| width_max / height_max  | int | max widget size. |
| background  | str | widget ground color. |
| button_color  | str | button color inside the widget. |
| separator  | bool | adds a simple horizontal line. |
| widget_box_setting  | func | adds a settings button to the advanced application menu. Expects function, method. |
| animation | str | If you change the size of the widget, the border color will change. |

<br>

**:large_blue_circle:  _widget methods_**

_.**resize_widget_box()**_ | This method allows you to change the size of the widget. The width_max or height_max parameters set its maximum size.
> [!TIP]
> This widget can launch functions, methods or additional settings menus. You can use tesSimpleSettingMenu and extend its capabilities. You can also create your own menu. To do this, use the: _widget_box_setting_ parameter.