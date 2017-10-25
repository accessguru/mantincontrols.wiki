## Project Description
This project is a compilation of three controls Enum Combobox, Toast Popups and Help Balloons.

## NuGet Packages

https://www.nuget.org/packages/Mantin.Controls.Wpf.Notification

`PM> Install-Package Mantin.Controls.Wpf.Notification `

https://www.nuget.org/packages/Mantin.Controls.Wpf.EnumComboBox

`PM> Install-Package Mantin.Controls.Wpf.EnumComboBox`

If you like this project, please donate to keep the project progressing.

![Donate](http://www.wpftutorial.net/images/donate.gif)

This project was created as an alternative to providing feedback to the user without a message box. I choose to do so by creating "Toast" that popup on the bottom of the screen, stack and fade away.

![Toast](https://raw.githubusercontent.com/accessguru/mantincontrols/master/docs/Home_Toast.png)

The second control in this library is a "Help Balloon". The intent is to put next to a control and when the user hovers over, it will display some helpful text, then fade away.

![](https://raw.githubusercontent.com/accessguru/mantincontrols/master/docs/Home_info.png)
![](https://raw.githubusercontent.com/accessguru/mantincontrols/master/docs/Home_help.png)
![](https://raw.githubusercontent.com/accessguru/mantincontrols/master/docs/Home_warning.png)

The new EnumComboBox allows you to directly bind an enum.

 ![](https://raw.githubusercontent.com/accessguru/mantincontrols/master/docs/Home_EnumComboBox.png)

### XAML:

`<enumComboBox:EnumComboBox EnumType="{x:Type demoApplication:Status}" SelectedValue="{Binding Status}" />`

I've also included a simple demo application that that shows how to use the library which is available [here](https://github.com/accessguru/mantincontrols/tree/TestApplication/Trunk).
