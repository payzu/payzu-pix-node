
# WithdrawBatchFinishedEvent

O lote como está no momento do envio.

## Properties

Name | Type
------------ | -------------
`id` | string
`clientReference` | string
`amount` | number
`status` | string
`itemCount` | number
`summary` | [WithdrawBatchFinishedEventSummary](WithdrawBatchFinishedEventSummary.md)
`createdAt` | Date
`queuedAt` | Date
`pendingAt` | Date
`finishedAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { WithdrawBatchFinishedEvent } from 'payzu-pix'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "clientReference": null,
  "amount": null,
  "status": null,
  "itemCount": null,
  "summary": null,
  "createdAt": null,
  "queuedAt": null,
  "pendingAt": null,
  "finishedAt": null,
  "updatedAt": null,
} satisfies WithdrawBatchFinishedEvent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WithdrawBatchFinishedEvent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


