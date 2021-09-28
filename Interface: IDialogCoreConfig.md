# Interface: IDialogCoreConfig

Optional user configuration.

Example:
```typescript
// Dialog core config object example.
const dialogCoreConfig = {
    DialogCoreConfig: {
       Width         : '500px',
       Height        : '500px',
       ButtonPosition: 'right',
       LayoutType: DialogLayoutDisplay.INFO,
       // LoaderComponent: // Any Angular component class name can be included as a loader.
       DisplayLoader: false // This will override LoaderComponent.
    }
 }
```

## Hierarchy

* *ISizes*

  ↳ **IDialogCoreConfig**

## Properties

### ButtonPosition

• `Optional` **ButtonPosition**: [*VerticalPosition*](../wiki/Home#verticalposition)

___

### DisplayLoader

• `Optional` **DisplayLoader**: *boolean*

___

### EscapeKeyClose

• `Optional` **EscapeKeyClose**: *boolean*

___

### FullScreen

• `Optional` **FullScreen**: *boolean*

Inherited from: GlobalInterface.ISizes.FullScreen

___

### Height

• `Optional` **Height**: *string*

Inherited from: GlobalInterface.ISizes.Height

___

### HideScrollbar

• `Optional` **HideScrollbar**: *boolean*

___

### LayoutType

• `Optional` **LayoutType**: [*DialogLayoutDisplay*](../wiki/Enum:%20DialogLayoutDisplay)

___

### LoaderComponent

• `Optional` **LoaderComponent**: *Type*<any\>

___

### MaxHeight

• `Optional` **MaxHeight**: *string*

Inherited from: GlobalInterface.ISizes.MaxHeight

___

### MaxWidth

• `Optional` **MaxWidth**: *string*

Inherited from: GlobalInterface.ISizes.MaxWidth

___

### MinHeight

• `Optional` **MinHeight**: *string*

Inherited from: GlobalInterface.ISizes.MinHeight

___

### MinWidth

• `Optional` **MinWidth**: *string*

Inherited from: GlobalInterface.ISizes.MinWidth

___

### Width

• `Optional` **Width**: *string*

Inherited from: GlobalInterface.ISizes.Width
