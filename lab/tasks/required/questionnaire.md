# Questionnaire — API Exploration

Fill in each answer below. Replace `___` with the correct value.

## Items endpoints

### GET /items

1. HTTP method: GET
2. Path: /items
3. Status code 200 Response body
4. Response type (array or object): 200 Successful Response

### GET /items/{item_id}

1. Status code (item found): Code Details
404
Undocumented
Error: Not Found
2. Status code (item not found): Code Description Links 200 Successful Response

### POST /items

1. HTTP method: http://127.0.0.1:42001/items/
2. Status code (created successfully): 200
Successful Response

### PUT /items/{item_id}

1. HTTP method: http://127.0.0.1:42001/items/5
2. Status code (updated successfully): 201 Response body

## Authentication

1. What happens when you call an endpoint without the API key? (status code): 401 Error: Unauthorized
2. Where do you set the API key value for Docker Compose? (file name): .env.docker.secret
