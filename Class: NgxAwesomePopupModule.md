# Class: NgxAwesomePopupModule

This is the main module of the library, it is crucial to be added within angular.app
imports as an example with optional argument, look: [IGlobalUserConfig](../wiki/Interface:%20IGlobalUserConfig)

```typescript
// app.module imports:
NgxAwesomePopupModule.forRoot({
    ColorList: {
           Primary  : '#ff9e00', // optional
           Secondary: '#989ea5', // optional
           Info     : '#2f8ee5', // optional
           Success  : '#3caea3', // optional
           Warning  : '#ffc107', // optional
           Danger   : '#e46464', // optional
           Light    : '#fbfbfb', // optional
           Dark     : '#343a40'  // optional
          }
})
```

## Constructors

### constructor

\+ **new NgxAwesomePopupModule**(`injector`: *Injector*, `gConfigService`: *GlobalConfigService*): [*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)

#### Parameters:

| Name | Type |
| :------ | :------ |
| `injector` | *Injector* |
| `gConfigService` | *GlobalConfigService* |

**Returns:** [*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)

## Methods

### forRoot

▸ `Static`**forRoot**(`globalConfig?`: [*IGlobalUserConfig*](../wiki/Interface:%20IGlobalUserConfig)): *ModuleWithProviders*<[*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)\>

#### Parameters:

| Name | Type |
| :------ | :------ |
| `globalConfig?` | [*IGlobalUserConfig*](../wiki/Interface:%20IGlobalUserConfig) |

**Returns:** *ModuleWithProviders*<[*NgxAwesomePopupModule*](../wiki/Class:%20NgxAwesomePopupModule)\>
