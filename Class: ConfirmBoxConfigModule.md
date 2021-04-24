# Class: ConfirmBoxConfigModule

This is the module that ignites Confirm box dialog, its purpose is to show popup in a
small dialog window in the middle of the screen. User can provide title, description and include buttons.
Confirm box is available in predefined layout types (enums): [DialogLayoutDisplay](../wiki/Enum:%20DialogLayoutDisplay).

It is crucial for user to add this module in angular.app imports.
Below is the example with (optional) default user configuration, that's what will be used if there is no
local config when popup is evoked, that means it can be overridden directly when popup is evoked.
For implementation look: [IConfirmBoxUserConfig](../wiki/Interface:%20IConfirmBoxUserConfig).

Example:
```typescript
// app.module imports:
ConfirmBoxConfigModule.forRoot({
   ConfirmBoxCoreConfig: {
      Width: '700px',
      LayoutType: DialogLayoutDisplay.DANGER,
      ButtonPosition: 'center'
   },
   Dispatch: {  // Optional default dispatch object.
      Title: 'Default title',
      Description: 'Default description'
   },
   Buttons     : [
      new ButtonMaker('Ok', 'ok', ButtonLayoutDisplay.PRIMARY),
      new ButtonMaker('Cancel', 'cancel', ButtonLayoutDisplay.SECONDARY)
   ]
})
```
* ConfirmBoxCoreConfig: [IConfirmBoxCoreConfig](../wiki/Interface:%20IConfirmBoxCoreConfig)
* Dispatch: [IDispatch](../wiki/Interface:%20IDispatch)
* Buttons: [IButton](../wiki/Interface:%20IButton)
* ButtonMaker: [ButtonMaker](../wiki/Class:%20ButtonMaker)

## Constructors

### constructor

\+ **new ConfirmBoxConfigModule**(): [*ConfirmBoxConfigModule*](../wiki/Class:%20ConfirmBoxConfigModule)

**Returns:** [*ConfirmBoxConfigModule*](../wiki/Class:%20ConfirmBoxConfigModule)

## Methods

### forRoot

▸ `Static`**forRoot**(`confirmBoxConfig?`: [*IConfirmBoxUserConfig*](../wiki/Interface:%20IConfirmBoxUserConfig)): *ModuleWithProviders*<[*ConfirmBoxConfigModule*](../wiki/Class:%20ConfirmBoxConfigModule)\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `confirmBoxConfig?` | [*IConfirmBoxUserConfig*](../wiki/Interface:%20IConfirmBoxUserConfig) |

**Returns:** *ModuleWithProviders*<[*ConfirmBoxConfigModule*](../wiki/Class:%20ConfirmBoxConfigModule)\>
