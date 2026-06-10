[Constance Urls Scraper](https://apify.com/getdataforme/constance-urls-scraper?fpr=data)

The Constance Urls Scraper is a powerful tool designed to extract detailed product information from the Constance website. This actor is ideal for businesses and individuals looking to gather comprehensive data on Constance's product offerings, including pricing, availability, and specifications.

## Features

- **Comprehensive Data Extraction**: Captures detailed product information including specifications, pricing, and availability.
- **High Data Quality**: Ensures accurate and up-to-date information with each run.
- **Efficient Performance**: Optimized for fast and reliable scraping of multiple URLs.
- **User-Friendly Interface**: Easy to configure and use, even for non-technical users.
- **Flexible Output Formats**: Export data in JSON, CSV, or Excel formats.
- **Automated Updates**: Schedule regular scraping to keep your data current.
- **Error Handling**: Robust error management to ensure uninterrupted data extraction.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | URLs to start with. | `["https://www.constance.com.br/rasteira-off-white-couro-enfeites-c565j7881/p"]` |

## Example Usage

### Example Input JSON

```
{
  "startUrls": [
    {
      "url": "https://www.constance.com.br/rasteira-off-white-couro-enfeites-c565j7881/p"
    }
  ]
}
```

### Example Output JSON

```
[
  {
    "url": "https://www.constance.com.br/rasteira-off-white-couro-enfeites-c565j7881/p",
    "title": "",
    "productId": "11272000",
    "productName": "Rasteira Off White Couro Enfeites",
    "productReference": "C565J7881",
    "brand": "CONSTANCE",
    "description": "Bonita e de qualidade, é assim que podemos definir a Rasteirinha de Couro da Constance...",
    "titleTag": "Rasteira Off White Couro Enfeites",
    "metaTagDescription": "Adquira a Rasteira Off White Couro Enfeite, disponível do 34 ao 40...",
    "linkText": "rasteira-off-white-couro-enfeites-c565j7881",
    "categoryId": "4",
    "releaseDate": "2026-04-01T00:00:00Z",
    "specifications": {
      "Material Externo": "Couro",
      "Altura do salto (cm)": "1",
      "Ocasião de Uso": "Casual",
      "Cor": "Off-White"
    },
    "skus": [
      {
        "itemId": "11272034",
        "name": "Rasteira Off White Couro Enfeites 34",
        "ean": "C565J788134",
        "size": "34",
        "price": 149.99,
        "listPrice": 189.99,
        "availableQuantity": 10
      }
      // Additional SKUs omitted for brevity
    ],
    "scrapedAt": "2026-04-13T07:43:25.916Z"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data for trend analysis and market insights.
- **Competitive Intelligence**: Monitor competitor pricing and product availability.
- **Price Monitoring**: Track price changes over time for strategic pricing decisions.
- **Content Aggregation**: Compile product information for content creation.
- **Academic Research**: Use data for research projects and case studies.
- **Business Automation**: Automate data collection for business intelligence.

## Installation and Usage

1. Search for "Constance Urls Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains detailed product information such as `productId`, `productName`, `description`, `specifications`, and `skus`. Each SKU includes `itemId`, `size`, `price`, and `availableQuantity`.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!