## API Endpoints

### Search

`GET /items/search?query={item_name}`

Retrieves a list of items given attributes to look for (e.g. item name)

#### Parameters:
| **Name**   | **Type** | **Description**              |
|:----------:|:--------:|:----------------------------:|
| item_name  | String   | Name of item to search for   |

#### Response:

```json
GET /items/search?query=some
Response: 200
[
    {
        "id": 4,
        "sellerId": 2,
        "conditionTypeId": 1,
        "categoryTypeId": 1,
        "itemName": "some other thing",
        "description": "desc",
        "price": 1.23,
        "itemSold": false,
        "itemRated": null,
        "rating": 3,
        "dateAdded": 1521403965000
    },
    {
        "id": 5,
        "sellerId": 2,
        "conditionTypeId": 1,
        "categoryTypeId": 1,
        "itemName": "some other thing 2",
        "description": "desc",
        "price": 1.23,
        "itemSold": false,
        "itemRated": null,
        "rating": 3,
        "dateAdded": 1521405945000
    }
]
```

***