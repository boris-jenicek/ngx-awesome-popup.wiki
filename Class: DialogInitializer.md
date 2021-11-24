# Class: DialogInitializer

This is the class that needs to be instantiated to set up and ignite a Dialog and create dynamic component,
its purpose is to render any angular component view with specific configuration from any angular typescript file.
Dynamic component means that user can evoke the popup from typescript and component view
is dynamically created with the Awesome Popup engine. There is no need to call any selector in HTML to create component view.

DialogInitializer can send data to child component (dynamic component) where data will be accessible with [DialogBelonging](../wiki/Class:%20DialogBelonging).

Below is the example with (some optional) user configuration,
it will override default configuration from app.module.

Example:
```typescript
 import {DialogInitializer, DialogLayoutDisplay, ButtonMaker, ButtonLayoutDisplay} from 'ngx-awesome-popup';<
 import {DynamicComponent} from './dynamic/dynamic.component';

 const newDialogPopup = new DialogInitializer(DynamicComponent); // Any Angular component.

 // Custom data will be sent to dynamic component available in dialogBelonging object.
 newDialogPopup.setCustomData({name: 'John', surname: 'Doe', id: 1});

 // Local config settings IDialogCoreConfig.
 newDialogPopup.setConfig({
     LayoutType: DialogLayoutDisplay.INFO, // SUCCESS | INFO | NONE | DANGER | WARNING
     Height: '500px',  // optional
     // MaxHeight: '600px',  // optional
     // MinHeight: '200px',  // optional
     // Width: '500px', // optional
     // MaxWidth: '600px', // optional
     // MinWidth: '200px', // optional
     // HideScrollbar: true, // optional, default is false
     // FullScreen: true, // optional, default is false
     // EscapeKeyClose: true, // optional, default is false
     // ButtonPosition: "left", // optional, default is "right"
     // LoaderComponent: Any Angular component,
     // CustomStyles: {
     //     ButtonSectionCSS: 'background: #333',
     //     ButtonCSS: 'font-size: 30px;',
     //     WrapperCSS: 'background: #333;'
     //   }
  });

 // Custom buttons, listener is available in child component in dialogBelonging object.
 newDialogPopup.setButtons([
     new ButtonMaker('Ok', 'ok', ButtonLayoutDisplay.PRIMARY),
     new ButtonMaker('Cancel', 'cancel', ButtonLayoutDisplay.SECONDARY) // SUCCESS | INFO | NONE | DANGER | WARNING | PRIMARY | SECONDARY | LINK | DARK | LIGHT
 ]);

 // Command to open dialog, it returns observable.
 newDialogPopup.openDialog$<any>().subscribe(resp => {
          console.log('response: ', resp.Payload);
      });
```
* IDialogCoreConfig: [IDialogCoreConfig](../wiki/Interface:%20IDialogCoreConfig)
* LayoutType: [DialogLayoutDisplay](../wiki/Enum:%20DialogLayoutDisplay)
* ButtonLayoutDisplay: [ButtonLayoutDisplay](../wiki/Enum:%20ButtonLayoutDisplay)
* ButtonMaker: [ButtonMaker](../wiki/Class:%20ButtonMaker)
* IDialogPublicResponse: [IDialogPublicResponse](../wiki/Interface:%20IDialogPublicResponse)

## Constructors

### constructor

\+ **new DialogInitializer**(`component`: *Type*<any\>): [*DialogInitializer*](../wiki/Class:%20DialogInitializer)

#### Parameters:

| Name | Type |
| :------ | :------ |
| `component` | *Type*<any\> |

**Returns:** [*DialogInitializer*](../wiki/Class:%20DialogInitializer)

## Methods

### openDialog$

▸ **openDialog$**<ResponsePayload\>(): *Observable*<[*IDialogPublicResponse*](../wiki/Interface:%20IDialogPublicResponse)<ResponsePayload\>\>

Generic method accept expected payload from dynamic child component.

#### Type parameters:

| Name | Default |
| :------ | :------ |
| `ResponsePayload` | *any* |

**Returns:** *Observable*<[*IDialogPublicResponse*](../wiki/Interface:%20IDialogPublicResponse)<ResponsePayload\>\>

___

### setButtons

▸ **setButtons**(`_Buttons`: [*IButton*](../wiki/Interface:%20IButton)[]): *void*

It accepts list of custom buttons

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_Buttons` | [*IButton*](../wiki/Interface:%20IButton)[] |

**Returns:** *void*

___

### setConfig

▸ **setConfig**(`_DialogConfig`: [*IDialogCoreConfig*](../wiki/Interface:%20IDialogCoreConfig)): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_DialogConfig` | [*IDialogCoreConfig*](../wiki/Interface:%20IDialogCoreConfig) |

**Returns:** *void*

___

### setCustomData

▸ **setCustomData**(`_CustomData`: *any*): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_CustomData` | *any* |

**Returns:** *void*
