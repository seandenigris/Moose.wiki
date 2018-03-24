# List - Default Selection
This example selects the first item:
```smalltalk
a list
	onChangeOfPort: #entity act: [ :pres :items |
	items ifNotEmpty: [ (pres pane port: #selection) value: items first ] ]
```