[README.md](https://github.com/user-attachments/files/36431949/README.md)
# PhilGEPS (local extension)

Adds fields needed to publish data from the Philippine Government Electronic Procurement System (PhilGEPS) that are not covered by OCDS 1.1 core or by an existing registered extension.

| Field | Type | PhilGEPS source | Notes |
|---|---|---|---|
| `Item.totalValue` | `Value` | Item Budget | The approved budget for the line item. Follows the `totalValue` naming used for `Project.totalValue` in the Project extension. `unit.value` can still be used for the unit price. |
| `Contract.identifiers` | array of `SimpleIdentifier` | Contract No | Same `identifiers` / `SimpleIdentifier` building block used for `Lot.identifiers` (Lots extension) and `Bid.identifiers` (Bids extension). Needed because several awards in one notice can share one contract number, so it cannot always be `contracts.id`. Scheme used: `PH-PHILGEPS-CONTRACTNO`. |

## Example

```json
{
  "tender": {
    "items": [
      {
        "id": "1",
        "description": "FARM MACHINERIES: FARM MACHINERY",
        "quantity": 1,
        "unit": {"name": "Piece", "value": {"amount": 321000, "currency": "PHP"}},
        "totalValue": {"amount": 321000, "currency": "PHP"}
      }
    ]
  },
  "contracts": [
    {
      "id": "001-2020-2947085",
      "awardID": "2947085",
      "identifiers": [{"scheme": "PH-PHILGEPS-CONTRACTNO", "id": "001-2020"}]
    }
  ]
}
```

## Hosting

Publish this folder (extension.json, release-schema.json, README.md) to a public URL, such as a GitHub repository, and put the URL of `extension.json` in the package's `extensions` array.
