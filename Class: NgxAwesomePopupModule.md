# Class: NgxAwesomePopupModule

This is the main module of the library, it is crucial to be added within angular.app
imports as an example with optional argument, look: [IGlobalUserConfig](../wiki/Interface:%20IGlobalUserConfig)
Style your application by adding a color list like in this example.

```typescript
// app.module imports:
NgxAwesomePopupModule.forRoot({
    colorList: {
           primary  : '#ff9e00', // optional
           secondary: '#989ea5', // optional
           info     : '#2f8ee5', // optional
           success  : '#3caea3', // optional
           warning  : '#ffc107', // optional
           danger   : '#e46464', // optional
           light    : '#fbfbfb', // optional
           dark     : '#343a40'  // optional
          }
})
```

## Constructors

### constructor

\+ **new NgxAwesomePopupModule**(`injector`: *Injector*): [*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)

#### Parameters:

| Name | Type |
| :------ | :------ |
| `injector` | *Injector* |

**Returns:** [*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)

## Methods

### forRoot

▸ `Static`**forRoot**(`globalConfig?`: [*IGlobalUserConfig*](../wiki/Interface:%20IGlobalUserConfig)): *ModuleWithProviders*<[*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `globalConfig?` | [*IGlobalUserConfig*](../wiki/Interface:%20IGlobalUserConfig) |

**Returns:** *ModuleWithProviders*<[*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)\>
