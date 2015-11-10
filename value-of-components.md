# Value of Components

## CheckBox component
* _(boolean)_ **getValue** : return check status of current component
* **setText** _(string)_ : set the text string of current component
* **check** _()_ : set the check status of current component as true
* **uncheck** _()_ : set the check status of current component as false

## RadioBox component
* _(boolean)_ **getValue** : return check status of current component
* **setText** _(string)_ : set the text string of current component
* **check** _()_ : set the check status of current component as true
* **uncheck** _()_ : set the check status of current component as false

## Toggle component
* _(boolean)_ **getValue** : return check status of current component
* **check** _()_ : set the check status of current component as true
* **uncheck** _()_ : set the check status of current component as false

## TextInput component
* _(string)_ **getValue** : return text string of current component
* **setValue** _(string)_ : set the text string of current component

## ScrollBar component
* _(number)_ **getValue** : return current scrolling value, the value is between minimum and maximum value set by 'setValueRange' method.
* **setValue** _(number)_ : change the scrolling position. the set value should between minimum and maximum value.
* **setValueRange** _(number,number)_ : set the minimum and maximum value, default range is (0,100)