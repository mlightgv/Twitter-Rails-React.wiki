
## ProductSearchEngine

Responsible for search and retrieve one or more products based on the product-type and options.

Public Methods : 

parameters: 
product_list: Array of Hashes
load_products(product_list)

product-type: String
options: Hash
return: Array of Hashes
search(product-type, options = {})

## ShoppingCart(cart)

Parameters: 
cart: Array of Hashes
Responsible for update and show the cart items.

Public Methods: 

Parameters:
product_search_engine: Object
set_search_engine(product_search_engine)
attribute: String
add_attribute(attribute)

## PriceCalculator

Responsible for calculate and return the total price.

Public Methods:  
parameters:
cart:  Array of Hashes
calculate_total_price
return: string

## ShoppingCartFactory

parameters: 
cart: Array of Hashes
Responsible for update the cart items orchestrating the ShoppingCart and the ProductSearchEngine objects.

Public Methods: 
parameters:
products: Array of Hashes
attribute: String
update_shopping_cart(products, attribute)
list_items
return: Array of Hashes

 
## ShoppingCartSummary

Responsible for format and print the result in the console.

Public Methods: 

parameters:
items: Array of Hashes
print_shopping_cart_summary(items)
total_price: String
print_total_price(total_price)

## FileParser

Responsible for validate and parse JSON Files. 

Note: It does not validate the JSON Files schema.

Public Methods: 

```ruby 
# Parameters:
# file_path: String

# Return: Array of Hashes

process!(file_path)
```

