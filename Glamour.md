# Cookbook
## Actions
There are presentation actions, which are always available, and selection actions, which are available when there is an item selected e.g. in a list

### Selection Actions from Magritte Description
Load `Magritte-GT`. Uses all descriptions tagged `<magritteActionDescription>`
`a list maAddSelectionActionsFor: MyDescribedClass new`

## Transformations
There are a few options:
- If all clients of a presentation will use the transformed object, use `#send:` e.g. `a list send: [ :versionNumber | [ db backupVersion: versionNumber ]`
- If you want to change the incoming entity of a presentation, send `#transformed:` to the transmission e.g. 
```smalltalk
browser transmit
	from: #transformation port: #acceptedCode;
	from: #backups;
	transformed: [ :trans :bu | self backup: bu transformedBy: trans ];
```
- If you want to change the data operated on, but leave the entity alone, send `#display:` e.g. `a list display: aBlock`.

## List - Default Selection
This example selects the first item:
```smalltalk
a list
	onChangeOfPort: #entity act: [ :pres :items |
	items ifNotEmpty: [ (pres pane port: #selection) value: items first ] ]
```

## Embedded Finder-Like Inspector
Like having the diving panes of a GT Playground
```smalltalk
a finder show: [ :b :object | object gtInspectorPresentationsIn: b inContext: GTInspector new ]
```

## Accept Code and Transmit
```smalltalk
a pharoScript 
	populate: #acceptedCode 
	icon: GLMUIThemeExtraIcons glamorousAccept 
	on: $s 
	entitled: 'Accept' 
	with: [:text | Compiler evaluate: text text ]
```
# Examples
1. [Simple-Persistence](https://github.com/seandenigris/Simple-Persistence) - SpBackupBrowser
2. [SmallWorld](https://github.com/seandenigris/Small-World) - `SmallProject>>#glamour`

| Feature | Description |Examples |
|---------|-------------|---------|
|Actions|See above|2|
|Selection Actions|See above|1,2|
|Magritte Sel. Actions|See above|1,2|
|List Icons|`list icon: [ :item \| ]`|1,2|
|List Filter|`#enableFilterWithAction:`|2|
|Columns,Unequal|`#column: #name span: factorNumber`|1|
|Accept Code & Transmit|See above|1|
|Change Item Appearance|`a list format: aBlock`|1|
|Transform (all three methods)|[See above](#transformations)|2|