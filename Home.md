# GauchoAPI Documentation

GauchoAPI is a web scraper API that gathers product information from multiple e-commerce websites. This document explains how to use the API to search for products.

## Base URL

All API requests should be made to the following base URL:
http://localhost:5000/


## Endpoints

### POST /scrape

The `/scrape` endpoint searches for products on multiple e-commerce websites and returns the results.

#### Request

- Method: `POST`
- URL: `/scrape`
- Content-Type: `application/json`
- Body:

  ```json
  {
    "query": "search term",
    "send_notifications": true or false (optional)
  }


Parameters
query (required): The search term for the products you want to find.
send_notifications (optional): If set to true, the API will send email notifications in case of errors while scraping. Default is false.
Response
Status: 200 OK

Content-Type: application/json

Body:
{
  "Fravega": [
    {
      "title": "Product title",
      "price": "Product price",
      "image_url": "Product image URL",
      "product_url": "Product URL"
    },
    ...
  ],
  "Garbarino": [
    ...
  ],
  "Perozzi": [
    ...
  ]
}


Example
Request:
POST http://localhost:5000/scrape
Content-Type: application/json

{
  "query": "televisor",
  "send_notifications": false
}

{
  "Fravega": [
    {
      "title": "Samsung 50-inch 4K Smart TV",
      "price": "$45,000",
      "image_url": "https://example.com/image.jpg",
      "product_url": "https://example.com/product"
    },
    ...
  ],
  "Garbarino": [
    ...
  ],
  "Perozzi": [
    ...
  ]
}

Error Handling
In case of errors, the API will return a JSON object with an error field describing the issue.

Example
Request
POST http://localhost:5000/scrape
Content-Type: application/json

{
  "send_notifications": false
}

Response:
{
  "error": "Query is missing"
}
