[Grailed Sellerreviews Scraper](https://apify.com/nifty.codes/grailed-sellerreviews-scraper?fpr=data)

This actor extracts Seller Reviews from Grailed. It collects feedback ratings, review text, and specific item metadata associated with each transaction. Use this tool to analyze seller reputation and buyer sentiment.

### Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Review Rating | Numeric star rating | 5 |
| Review Text | Written feedback from the buyer | Fast shipping and item as described. |
| Review Date | Date the review was posted | 2023-10-15 |
| Review Tags | Tags assigned to the review | Quick Responder, Speedy Shipper |
| Item Title | Name of the sold item | Vintage Rick Owens Ramones |
| Item Price | Sale price of the item | 450 |
| Item Category | Product category | Footwear |
| Item Designer | Brand or designer name | Rick Owens |
| Item Size | Size of the sold item | 42 |
| Item URL | Link to the original listing | [https://www.grailed.com/listings/12345](https://www.grailed.com/listings/12345) |
| Item Photo | URL of the primary item image | [https://cdn.fs.grailed.com/api/file/example.jpg](https://cdn.fs.grailed.com/api/file/example.jpg) |

### Input

- `urls`: Array of Grailed seller feedback page URLs.
- `maxItems`: Maximum number of reviews to scrape per URL. Default is 100.

### Example Input

```
{
  "urls": ["https://www.grailed.com/users/12345/feedback"],
  "maxItems": 50
}
```

### Example Output

```
[
  {
    "reviewRating": 5,
    "reviewText": "Great seller. Item arrived in perfect condition.",
    "reviewDate": "2024-01-20",
    "reviewTags": ["Trusted Seller", "Speedy Shipper"],
    "itemTitle": "Box Logo Hoodie",
    "itemPrice": "300",
    "itemCategory": "Sweatshirts",
    "itemDesigner": "Supreme",
    "itemSize": "L",
    "itemUrl": "https://www.grailed.com/listings/54321",
    "itemPhoto": "https://cdn.fs.grailed.com/api/file/img1.jpg"
  },
  {
    "reviewRating": 4,
    "reviewText": "Took a few days to ship but item is legit.",
    "reviewDate": "2024-01-18",
    "reviewTags": ["Quick Responder"],
    "itemTitle": "Air Jordan 1 Retro High",
    "itemPrice": "250",
    "itemCategory": "Sneakers",
    "itemDesigner": "Jordan Brand",
    "itemSize": "10.5",
    "itemUrl": "https://www.grailed.com/listings/98765",
    "itemPhoto": "https://cdn.fs.grailed.com/api/file/img2.jpg"
  }
]
```

### Want more from Grailed?

This actor only covers **Seller Reviews**. The full **Grailed Scraper** browser extension also includes **Products in a List, Listing Details, Seller Profile Details, Seller Followers/Following** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the Grailed Scraper extension](https://nifty.codes/e/grailed-scraper)**

### Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.