
# GetUser200ResponseServiceFee

Tarifas de entrada, saída e transferência interna da conta, em reais.

## Properties

Name | Type
------------ | -------------
`cashInMinimum` | number
`cashInFixed` | number
`cashInPercent` | number
`cashOutMinimum` | number
`cashOutFixed` | number
`cashOutPercent` | number
`internalTransferOutMinimum` | number
`internalTransferOutFixed` | number
`internalTransferOutPercent` | number
`internalTransferInMinimum` | number
`internalTransferInFixed` | number
`internalTransferInPercent` | number

## Example

```typescript
import type { GetUser200ResponseServiceFee } from 'payzu-pix'

// TODO: Update the object below with actual values
const example = {
  "cashInMinimum": null,
  "cashInFixed": null,
  "cashInPercent": null,
  "cashOutMinimum": null,
  "cashOutFixed": null,
  "cashOutPercent": null,
  "internalTransferOutMinimum": null,
  "internalTransferOutFixed": null,
  "internalTransferOutPercent": null,
  "internalTransferInMinimum": null,
  "internalTransferInFixed": null,
  "internalTransferInPercent": null,
} satisfies GetUser200ResponseServiceFee

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetUser200ResponseServiceFee
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


