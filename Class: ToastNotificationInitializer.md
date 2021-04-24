# Class: ToastNotificationInitializer

This is the class that needs to be instantiated to set up and ignite a ToastNotification,
its purpose is to show short notification to end-user, or even interact with user.
It can be evoked from any angular typescript file.

Below is the example with (some optional) user configuration,
it will override default configuration from app.module.

Example:
```typescript
// Create the initializer.
const newToastNotification = new ToastNotificationInitializer();

// Set desired Title.
newToastNotification.setTitle('Warning!');

// Set desired Description.
newToastNotification.setDescription('Form is not valid!');

// Set desired configuration.
newToastNotification.setConfig({
     LayoutType: DialogLayoutDisplay.WARNING
  });

// Open a ToastNotification.
newConfirmBox.openConfirmBox$().subscribe(resp => {
  console.log('confirmBox response: ', resp);
 });
```
* IToastCoreConfig: [IToastCoreConfig](../wiki/Interface:%20IToastCoreConfig)
* LayoutType: [DialogLayoutDisplay](../wiki/Enum:%20DialogLayoutDisplay)
* IToastNotificationPublicResponse: [IToastNotificationPublicResponse](../wiki/Interface:%20IToastNotificationPublicResponse)

## Constructors

### constructor

\+ **new ToastNotificationInitializer**(): [*ToastNotificationInitializer*](../wiki/Class:%20ToastNotificationInitializer)

**Returns:** [*ToastNotificationInitializer*](../wiki/Class:%20ToastNotificationInitializer)

## Methods

### openToastNotification$

▸ **openToastNotification$**(): *Observable*<[*IToastNotificationPublicResponse*](../wiki/Interface:%20IToastNotificationPublicResponse)\>

**Returns:** *Observable*<[*IToastNotificationPublicResponse*](../wiki/Interface:%20IToastNotificationPublicResponse)\>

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

▸ **setConfig**(`_ToastNotificationConfig`: [*IToastCoreConfig*](../wiki/Interface:%20IToastCoreConfig)): *void*

#### Parameters:

| Name | Type |
| :------ | :------ |
| `_ToastNotificationConfig` | [*IToastCoreConfig*](../wiki/Interface:%20IToastCoreConfig) |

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
