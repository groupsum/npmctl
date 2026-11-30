# Access-list CRUD

On stock Nginx Proxy Manager versions whose OpenAPI schema rejects the access-list `meta` field, including 2.17.1, npmctl treats access lists as externally managed. Create and maintain the list through Nginx Proxy Manager. Set `access_list_id` to its numeric ID in the desired proxy host.

An `access_lists` declaration on such an API produces a plan conflict before any mutation. Where the API accepts ownership metadata, the existing managed declaration and `access_list_ref` workflow remain available.
