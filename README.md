# Booking Taxis Scraper

![banner](https://i.ibb.co/5WTzfTNQ/booking-taxis-cover.png)

The **Booking Taxis Scraper** is an Apify actor that extracts airport and city transfer offers from Booking.com Taxis. It searches by pickup and dropoff locations with dates and times, supports currency selection and passenger count, and returns structured offers with price, vehicle details, supplier info, distance/duration, cancellation policy, and more.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-uT0ceGRrt9LxLyEHP-UKpV9ddg7c-Icon_%281%29.jpeg" alt="Booking Taxis Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/booking-taxis-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


---


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.1.2` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `booking-taxis-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## ✨ Key Features

- **Pickup & dropoff search**: Look up transfers between any two locations (airports, hotels, POIs).
- **Date, time & passengers**: Control pickup/return dates and times, and number of adults.
- **Currency selection**: Get prices in your preferred currency (e.g., USD, EUR, GBP).
- **Rich offer details**: Price, car model, capacity, supplier, cancellation and grace periods.
- **Round trip support**: Optionally fetch return journey data, when available.

---

## 💡 Why It's Important

Booking.com Taxis aggregates transfer options across suppliers. With this actor, you can:

- **Compare transfer options** across routes, dates, and times.
- **Analyze pricing and policies** like free cancellation and lead times.
- **Automate monitoring** of availability for specific routes.

---

## 👤 Who Is It For?

This actor is a great fit for:

- **Travel agencies and mobility operators** curating airport/city transfers.
- **Market researchers and analysts** studying route demand and pricing.
- **Developers and data teams** integrating transfer data into products and dashboards.

---

## 🚀 Business Use Cases

- **Route price tracking**: Monitor airport-to-city transfer prices across dates.
- **Supplier benchmarking**: Compare vehicle classes, pricing, and policies by supplier.
- **Operational insights**: Check frequency, grace periods, and cancellation windows.

---

## 🛠 Input Schema

```json
{
  "pickupLocationQuery": "Charles de Gaulle Airport (CDG), France", // Required: pickup location text
  "dropoffLocationQuery": "Eiffel Tower, Paris", // Required: dropoff location text
  "pickupDate": "2025-10-03", // Required: YYYY-MM-DD
  "returnDate": "2025-10-10", // Optional: YYYY-MM-DD (for return journey)
  "pickupTime": "12:00:00", // Required: HH:MM:SS (24h)
  "returnTime": "22:30:00", // Optional: HH:MM:SS (24h)
  "currency": "USD", // Required: 3-letter ISO (e.g., USD, EUR, GBP)
  "numberOfAdults": 5, // Required: integer, 1–16
  "proxyConfiguration": {
    // Optional: Apify proxy configuration
    "useApifyProxy": false
  }
}
```

Notes:

- **Required**: `pickupLocationQuery`, `dropoffLocationQuery`, `pickupDate`, `pickupTime`, `currency`, `numberOfAdults`.
- `pickupDate`/`returnDate` must match `YYYY-MM-DD`.
- `pickupTime`/`returnTime` must match `HH:MM:SS` (24-hour).
- `currency` must be a valid 3-letter ISO code from the actor's supported list.
- Use `proxyConfiguration` for Apify proxy settings.

---

## 📦 Output Schema

```json
{
  "resultReference": "3",
  "supplierID": 1010,
  "supplierLocationID": 2866,
  "predictedPickupDateTime": "2025-10-03 09:00:00.000",
  "bags": 8,
  "meetAndGreet": true,
  "publicTransport": false,
  "imageUrl": "https://cdn.rideways.com/images/cars/executive-people-carrier.jpg",
  "drivingDistance": 32.75,
  "duration": 45,
  "maxPassenger": "7",
  "originalPrice": null,
  "price": 114.13,
  "currency": "USD",
  "hourFrom": "00:00",
  "hourUntil": "24:00",
  "frequencyMins": null,
  "twentyFourHourCancellation": false,
  "twoHourCancellation": true,
  "nonRefundable": false,
  "type": "CAR",
  "carDetails": {
    "model": "Mercedes V-Class",
    "modelDescription": "Mercedes V-Class or similar",
    "description": "Executive People Carrier"
  },
  "link": "/bookingDetails/944c49c9-bda8-4326-9d6e-f40533c85bca/3?lang=en-gb&currency=USD",
  "supplierCategory": "GOLD",
  "supplierName": "Das Transport",
  "cancellationLeadTimeMinutes": 1440,
  "priceRuleID": 19504,
  "priceDiscountPercentage": 0,
  "estimatedDriverPickupTimeMinutes": null,
  "gracePeriod": null,
  "supplierLeadTimeType": null,
  "pickupLocation": {
    "locationId": "ChIJW89MjgM-5kcRLKZbL5jgKwQ",
    "name": "Charles de Gaulle Airport (CDG), 95700 Roissy-en-France, France",
    "postcode": "95700",
    "city": "Roissy-en-France",
    "country": "FR",
    "timezone": "Europe/Paris",
    "latLng": {
      "latitude": 49.0096906,
      "longitude": 2.5479245
    },
    "airportCode": "CDG",
    "establishment": "Charles de Gaulle Airport (CDG)",
    "locationType": "AIRPORT",
    "description": "95700 Roissy-en-France, France"
  },
  "dropoffLocation": {
    "locationId": "ChIJLU7jZClu5kcR4PcOOO6p3I0",
    "name": "Eiffel Tower, Av. Gustave Eiffel, 75007 Paris, France",
    "postcode": "75007",
    "city": "Paris",
    "country": "FR",
    "latLng": {
      "latitude": 48.85837009999999,
      "longitude": 2.2944813
    },
    "establishment": "Eiffel Tower",
    "airportCode": null,
    "locationType": "HOTEL",
    "description": "Av. Gustave Eiffel, 75007 Paris, France"
  },
  "returnJourneyData": {
    // nullable
    "resultReference": "3",
    "supplierID": 2507,
    "supplierLocationID": 5215,
    "predictedPickupDateTime": "2025-10-10 19:30:00.000",
    "bags": 7,
    "meetAndGreet": true,
    "publicTransport": false,
    "imageUrl": "https://cdn.rideways.com/images/cars/executive-people-carrier.jpg",
    "drivingDistance": 32.79,
    "duration": 39,
    "maxPassenger": "7",
    "originalPrice": null,
    "price": 106.15,
    "currency": "USD",
    "hourFrom": "00:00",
    "hourUntil": "24:00",
    "frequencyMins": null,
    "twentyFourHourCancellation": false,
    "twoHourCancellation": true,
    "nonRefundable": false,
    "type": "CAR",
    "carDetails": {
      "model": "Mercedes V-Class",
      "modelDescription": "Mercedes V-Class or similar",
      "description": "Executive People Carrier"
    },
    "link": "/bookingDetails/outbound/944c49c9-bda8-4326-9d6e-f40533c85bca/return/31388647-edcb-4792-b038-6bf1eb417ef6/3",
    "supplierCategory": "GOLD",
    "supplierName": "Talixo",
    "cancellationLeadTimeMinutes": 180,
    "priceRuleID": 19504,
    "priceDiscountPercentage": 0,
    "estimatedDriverPickupTimeMinutes": null,
    "gracePeriod": null,
    "supplierLeadTimeType": null
  }
}
```

Notes:

- `returnJourneyData` could be nullable if the no return date was provided.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
