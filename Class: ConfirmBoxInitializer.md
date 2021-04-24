# Class: ConfirmBoxInitializer

This is the class that needs to be instantiated to set up and ignite a ConfirmBox and create content.
Its purpose is to get confirmation response from end-user. It can be called from any angular
typescript file.

Below is example with (some optional) user configuration,
it will override default configuration from app.module.

Example:
```typescript
// Create the initializer.
const newConfirmBox = new ConfirmBoxInitializer();

// Set desired dispatch: _Title: string, _Description: string.
newConfirmBox.setDispatch('Are you sure?', 'That action will delete user!');

// Set desired configuration.
newConfirmBox.setConfig({
     LayoutType: DialogLayoutDisplay.DANGER
  });

// Set button labels.
newConfirmBox.setButtonLabels('YES', 'NO');

// Open a ConfirmBox, and get clicked button-id in response.
newConfirmBox.openConfirmBox$().subscribe(resp => {
  // IConfirmBoxPublicResponse
  console.log('confirmBox response: ', resp);
 });
```
* IConfirmBoxCoreConfig: [IConfirmBoxCoreConfig](../wiki/Interface:%20IConfirmBoxCoreConfig)
* LayoutType: [DialogLayoutDisplay](../wiki/Enum:%20DialogLayoutDisplay)
* IConfirmBoxPublicResponse: [IConfirmBoxPublicResponse](../wiki/Interface:%20IConfirmBoxPublicResponse)

## Constructors

### constructor

\+ **new ConfirmBoxInitializer**(): [*ConfirmBoxInitializer*](../wiki/Class:%20ConfirmBoxInitializer)

**Returns:** [*ConfirmBoxInitializer*](../wiki/Class:%20ConfirmBoxInitializer)

## Methods

### openConfirmBox$

▸ **openConfirmBox$**(): *Observable*<[*IConfirmBoxPublicResponse*](../wiki/Interface:%20IConfirmBoxPublicResponse)\>

**Returns:** *Observable*<[*IConfirmBoxPublicResponse*](../wiki/Interface:%20IConfirmBoxPublicResponse)\>

___

### setButtonLabels

▸ **setButtonLabels**(`_Confirm`: *string*, `_Decline?`: *string*): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_Confirm` | *string* |
| `_Decline?` | *string* |

**Returns:** *void*

___

### setButtons

▸ **setButtons**(`_Buttons`: [*IButton*](../wiki/Interface:%20IButton)[]): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_Buttons` | [*IButton*](../wiki/Interface:%20IButton)[] |

**Returns:** *void*

___

### setConfig

▸ **setConfig**(`_ConfirmBoxCoreConfig`: [*IConfirmBoxCoreConfig*](../wiki/Interface:%20IConfirmBoxCoreConfig)): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_ConfirmBoxCoreConfig` | [*IConfirmBoxCoreConfig*](../wiki/Interface:%20IConfirmBoxCoreConfig) |

**Returns:** *void*

___

### setDescription

▸ **setDescription**(`_Description`: *string*): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_Description` | *string* |

**Returns:** *void*

___

### setDispatch

▸ **setDispatch**(`_Title`: *string*, `_Description?`: *string*): *void*

#### Parameters:

| Name | Type | Default value |
| :------ | :------ | :------ |
| `_Title` | *string* | - |
| `_Description` | *string* | null |

**Returns:** *void*

___

### setTitle

▸ **setTitle**(`_Title`: *string*): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_Title` | *string* |

**Returns:** *void*
