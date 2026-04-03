## Backend server running

HTTP endpoint (/api/productlist) returns correct structured JSON according to API response specifications. Tested using POSTMAN API client.

![2](https://github.com/user-attachments/assets/d9e52447-7667-4957-944b-bf2937742885)

## Blazor front end running 

When "Fetch product" Blazor page loads, API call to HTTP endpoint (/api/productlist) is successful and displays list of products with item details.

![1](https://github.com/user-attachments/assets/63cfc3bc-fcb9-42d8-8615-470a4f2f90b7)

Click "Clear all products" button, all items in "products" list variable is cleared, Blazor page updates accordingly to show empty html content.

![3](https://github.com/user-attachments/assets/4d6d857e-20b5-4189-b56c-ffd3bd946d65)

Click "Load products" button, to make API call to HTTP endpoint (/api/productlist) and load product list on demand, outcome is successful. Section displays list of products with item details.

![4](https://github.com/user-attachments/assets/0973cc58-5953-40f7-9933-44c06b0ba2fc)

