
# WithdrawBatchItemRefusedEvent

O item do lote como está no momento do envio.

## Properties

Name | Type
------------ | -------------
`id` | string
`batchId` | string
`position` | number
`clientReference` | string
`amount` | number
`pixKey` | string
`pixType` | string
`description` | string
`virtualAccount` | string
`status` | string
`refusal` | [WithdrawBatchItemRefusedEventRefusal](WithdrawBatchItemRefusedEventRefusal.md)
`createdAt` | Date
`queuedAt` | Date
`refusedAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { WithdrawBatchItemRefusedEvent } from 'payzu-pix'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "batchId": null,
  "position": null,
  "clientReference": null,
  "amount": null,
  "pixKey": null,
  "pixType": null,
  "description": null,
  "virtualAccount": null,
  "status": null,
  "refusal": null,
  "createdAt": null,
  "queuedAt": null,
  "refusedAt": null,
  "updatedAt": null,
} satisfies WithdrawBatchItemRefusedEvent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WithdrawBatchItemRefusedEvent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


