## Google API

If we use a the Google API we need to use the [_Places API_](https://console.cloud.google.com/apis/library/places-backend.googleapis.com?inv=1&invt=Abxzhw) and this is the [_new Places API_](https://console.cloud.google.com/apis/library/places.googleapis.com?inv=1&invt=Abxzhw). It has a list of useful tools: 

- [Nearby search ](https://developers.google.com/maps/documentation/places/web-service/nearby-search?hl=fr): Search for matching place types within a specified area.

- [Place details ](https://developers.google.com/maps/documentation/places/web-service/place-details?hl=fr): Return detailed information about a specific place, including user reviews.

- [Place photo ](https://developers.google.com/maps/documentation/places/web-service/place-photos?hl=fr): Return the most relevant photos for a place from Google users and business owners.

Here you can find the [prices](https://developers.google.com/maps/billing-and-pricing/pricing?hl=fr) of all Google APIs. It seems quite expensive if we will extend the app further. We will be paying a lot for the important information but we will not be using more than 80% of what we pay for. 
Quick review: 
- 5 000 free calls per month for Nearby Search Pro but lacking check [options](https://developers.google.com/maps/documentation/places/web-service/nearby-search?hl=fr) 
- 1 000 free calls per month for Nearby Search Entreprise 


---

## Tripadvisor API

Easier to use, here is [documentation](https://tripadvisor-content-api.readme.io/reference/overview). However less available infomration.

- [Location Details](https://tripadvisor-content-api.readme.io/reference/getlocationdetails) provides access to comprehensive information about a location such as name, address, rating, and URLs for the listing on Tripadvisor.

- [Location Photos](https://tripadvisor-content-api.readme.io/reference/getlocationphotos) provides access to high-quality recent photos for a specific location.

- [Location Reviews](https://tripadvisor-content-api.readme.io/reference/getlocationreviews) provides most recent reviews for a specific location.

- [Location Search](https://tripadvisor-content-api.readme.io/reference/searchforlocations) returns a list of locations for a given search query.

- [Nearby Location Search](https://tripadvisor-content-api.readme.io/reference/searchfornearbylocations) returns a list of locations found near the given latitude/longitude.

Here are a summary of the prices:
- Access search APIs for no charge
- 5,000 free calss per month to access location details, photos or reviews
- Up to 5 reviews and 5 photos per location
- After €0.00895 per request (~9€/CPM)

Side advantages: Affiliation program