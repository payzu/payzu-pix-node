
# WithdrawBatchFinishedEventSummary

Quantidade e valor dos itens por situação. Só vêm as situações com algum item.

## Properties

Name | Type
------------ | -------------
`processed` | [WithdrawBatchFinishedEventSummaryProcessed](WithdrawBatchFinishedEventSummaryProcessed.md)
`refused` | [WithdrawBatchFinishedEventSummaryRefused](WithdrawBatchFinishedEventSummaryRefused.md)

## Example

```typescript
import type { WithdrawBatchFinishedEventSummary } from 'payzu-pix'

// TODO: Update the object below with actual values
const example = {
  "processed": null,
  "refused": null,
} satisfies WithdrawBatchFinishedEventSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WithdrawBatchFinishedEventSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


