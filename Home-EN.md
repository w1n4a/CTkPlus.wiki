# CTkPlus

The CTkPlus library completely matches the CustomTkinter style and integrates seamlessly into graphical applications, providing a set of additional user interface components.

<hr>

## Customization Capabilities

All components support appearance adjustment via standard CustomTkinter keyword arguments. Configuration options include:

<ul>
  <li><b>Color Schemes:</b> Passing HEX codes or system parameters to <code>fg_color</code>, <code>hover_color</code>, and <code>text_color</code> arguments for adaptation to the system palette.</li>
  <li><b>Element Geometry:</b> Dimensions management via <code>width</code> and <code>height</code> properties, as well as corner rounding radius via <code>corner_radius</code>.</li>
  <li><b>Data Binding:</b> Integration with standard <code>StringVar</code> objects for dynamic update and status reading of the widgets.</li>
</ul>

<hr>

## Available Components

<table>
  <tr>
    <td><b>Widget Name</b></td>
    <td><b>Functionality and Customization Parameters</b></td>
  </tr>
  <tr>
    <td><b>CTkSpinBox</b></td>
    <td>A component for step-by-step selection of numerical values with arrow control buttons. Supports limits via <code>range</code> and change steps via <code>step</code>.</td>
  </tr>
  <tr>
    <td><b>CTkSelector</b></td>
    <td>A widget designed for selecting fixed parameters from a predefined list of options.</td>
  </tr>
  <tr>
    <td><b>CTkMultiList</b></td>
    <td>An interface container providing multi-selection of items based on a scrollable frame area.</td>
  </tr>
  <tr>
    <td><b>CTkEntry</b></td>
    <td>A modified text entry field featuring built-in event handling for linked variable updates.</td>
  </tr>
  <tr>
    <td><b>CTkEntryButton</b></td>
    <td>A combined control element that integrates an entry field and an action initialization button.</td>
  </tr>
</table>

<hr>

## Initialization

Stable version package installation:
```bash
pip install ctkplus
```

Basic example of integrating a widget into the application structure:

```python
import customtkinter as ctk
import ctkplus as ctp

app = ctk.CTk()
app.geometry("500x400")

spinbox = ctp.CTkSpinBox(
    master=app, 
    start_num=28, 
    range=(0, 200), 
    step=1
)
spinbox.pack(pady=20, padx=20)

app.mainloop()
```
