# Vehicle Imagery

<a href="https://vehicleimagery.com/documentation">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vehicleimagery/vehicleimagery/main/docs/banner-dark.webp">
  <img src="https://raw.githubusercontent.com/vehicleimagery/vehicleimagery/main/docs/banner-light.webp" alt="A code change that removes &quot;Photo coming soon&quot; and adds the image of a Porsche 911 GT3 RS" width="1000">
</picture>
</a>

**Car images through an API.** Name the brand, model and year, pick a factory paint color and a camera view, and get the picture back as PNG, WebP or AVIF. Every car has the same framing and the same light, so a page with fifty brands still looks like one catalog.

[Website](https://vehicleimagery.com) · [Documentation](https://vehicleimagery.com/documentation) · [Vehicle coverage](https://vehicleimagery.com/coverage) · [Contact](https://vehicleimagery.com/contact)

## Who uses it for what

| For | What it gives you |
| --- | --- |
| **Dealer websites** | A picture for every car in stock, before the photographer has been there. [Read the guide](https://github.com/vehicleimagery/vehicleimagery-sdk/blob/main/docs/dealer-websites.md) |
| **Marketplaces** | One consistent image per model for search results and model pages |
| **Leasing and fleet** | The ordered car in the ordered color, months before delivery |
| **Automotive software** | Pictures inside inventory, quoting and CRM screens |

## Pick your tool

| You work with | Use |
| --- | --- |
| TypeScript or JavaScript | [vehicleimagery-sdk](https://github.com/vehicleimagery/vehicleimagery-sdk) |
| Python | [vehicleimagery-python](https://github.com/vehicleimagery/vehicleimagery-python) |
| PHP | [vehicleimagery-php](https://github.com/vehicleimagery/vehicleimagery-php) |
| Go | [vehicleimagery-go](https://github.com/vehicleimagery/vehicleimagery-go) |
| Claude, Cursor or another AI assistant | [vehicleimagery-mcp](https://github.com/vehicleimagery/vehicleimagery-mcp) |
| Claude Code | [vehicleimagery-plugin](https://github.com/vehicleimagery/vehicleimagery-plugin) and [vehicleimagery-skills](https://github.com/vehicleimagery/vehicleimagery-skills) |
| n8n | [n8n-nodes-vehicleimagery](https://github.com/vehicleimagery/n8n-nodes-vehicleimagery) |
| Node-RED | [node-red-vehicleimagery](https://github.com/vehicleimagery/node-red-vehicleimagery) |
| Strapi | [strapi-plugin-vehicleimagery](https://github.com/vehicleimagery/strapi-plugin-vehicleimagery) |
| Dify | [Dify Marketplace](https://marketplace.dify.ai/plugins/vehicleimagery/vehicleimagery) ([source](https://github.com/vehicleimagery/dify-plugin-vehicleimagery)) |
| Postman | [Public workspace](https://www.postman.com/vehicleimagery) |
| Ruby, C#, Java or curl | [car-image-api-examples](https://github.com/vehicleimagery/car-image-api-examples) |
| Anything else | [OpenAPI description](https://api.vehicleimagery.com/api/openapi.json) |

## One request

```bash
curl -H "x-api-key: $VI_API_KEY" \
  "https://api.vehicleimagery.com/api/Volkswagen/Golf/2024/Hatchback/Life/front_left?format=webp&width=1200"
```

The answer is JSON with a signed `image_url` that goes straight into an `<img>` tag.

## Access

Vehicle Imagery is a service for businesses, and keys are issued on request. Tell us what you are building: [vehicleimagery.com/contact](https://vehicleimagery.com/contact).

113 brands in the catalog · based in Kirchheimbolanden, Germany · [LinkedIn](https://www.linkedin.com/company/vehicle-imagery/) · [YouTube](https://www.youtube.com/@Vehicleimagery)
