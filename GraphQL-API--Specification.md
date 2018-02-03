## GraphQL API Specification
<table>
<tr>
  <td>Document status</td><td>DRAFT</td>
</tr>
<tr>
  <td>Document owner</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
<tr>
  <td>Designer</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
</table>

## Get Users
### Request

Type: POST

URL: http://warehouse.graphql.com

Body:

| Property name | Type          | Description  |
| ------------- |:-------------|:-----|
| id            | string       | User id |
| name          | string       | User name |
| email         | string       | User email |

Body Sample:
```
query users {
   users {
    id,
    name,
    email
  }
}
```
### Response
Body Sample:
```
{
  "data": {
    "users": [
      {
        "id": "67f5c590-0bf3-473a-a9b0-018b2349293a",
        "name": "Anton",
        "email": "anton@gmail.com"
      }
    ]
  }
}
```
## Get User by id
### Request

Type: POST

URL: http://warehouse.graphql.com

Body:

| Property name | Type          | Description  |
| ------------- |:-------------|:-----|
| id            | string       | User id |
| name          | string       | User name |
| email         | string       | User email |

Body Sample:
```
query user {
   users(id:"67f5c590-0bf3-473a-a9b0-018b2349293a") {
    id,
    name,
    email
  }
}
```
### Response
Body Sample:
```
{
  "data": {
    "users": [
      {
        "id": "67f5c590-0bf3-473a-a9b0-018b2349293a",
        "name": "Anton",
        "email": "anton@gmail.com"
      }
    ]
  }
}
```

## Get Categories
### Request

Type: POST

URL: http://warehouse.graphql.com

Category body:

| Property name | Type         | Description  |
| ------------- |:-------------|:-----|
| id            | string       | Category id |
| name          | string       | Catgory name |
| description   | string       | Category description |
| products      | string[]     | Category products |

Product body:

| Property name | Type         | Description  |
| ------------- |:-------------|:-----|
| id            | string       | Product id |
| name          | string       | Product name |
| description   | string       | Product description |
| sku           | string       | Product SKU |
| price         | number       | Product Price |
| count         | number       | Available count |

Body Sample:
```
query categories {
 categories {
    id,
    name,
    description,
    products {
      id,
      sku,
      price,
      name,
      description,
      count
     }
   }
}
```
### Response
Body Sample:
```
{
  "data": {
    "categories": [
      {
        "id": "67f5c590-0bf3-473a-a9b0-018b2349293a",
        "name": "Kids",
        "description": "Kids clothes ...",
        "products": [
          {
            "id": "67f5c590-0bf3-473a-a9b0-018b2349293a",
            "sku": "sku-123",
            "price": 500,
            "name": "Pants 2000",
            "description": "Best pants for rain",
            "count": 45
          }
        ]
      }
    ]
  }
}
```