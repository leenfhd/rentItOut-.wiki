
## External API Documentation

### API Name
**Device Location API**

### Purpose
This API is used to retrieve the geographic location of a device based on its IP address.

### Endpoint
```
https://ipinfo.io/json
```

### Authentication
An API key is required to access the location data.

- **Header**: Add the API key in the `Authorization` header or as a URL parameter (depending on the specific requirements of the API).

### Request Format
The API is accessed via a `GET` request:

```http
GET https://ipinfo.io/json?token=YOUR_API_KEY
```

Replace `YOUR_API_KEY` with your actual API key.

### Response
The API returns a JSON object containing information such as the IP address, city, region, country, location coordinates, and timezone.





