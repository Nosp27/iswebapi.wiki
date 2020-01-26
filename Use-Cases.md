# Web api Use Cases
## Basic get information
1. Send `GET` request to `/regions` or `/categories`
2. Login in Okta authorization form
3. Get JSON list with needed entities
4. Load images by id for each imageId provided for entity by sending get request to `/image/{imageId}`

## Get facilities
1. Send `POST` request to `/facilities` with JSON object with fields named 'regions' and 'categories'
2. Login in Okta authorization form
3. Get facilities matching given criteria
4. Load images by id for each imageId provided for entity by sending get request to `/image/{imageId}`