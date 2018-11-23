
## ProductSearchEngine

Responsible for search and retrieve one or more products based on the product-type and options.

Public Methods : 

```ruby 
# Parameters: 
# product_list: Array of Hashes

load_products(product_list)

# Parameters: 
# product-type: String
# options: Hash (optional)
# return: Array of Hashes

search(product-type, options = {})
```

## ShoppingCart(cart)

# Parameters: 
# cart: Array of Hashes
Responsible for update and show the cart items.

Public Methods: 

```ruby 
# Parameters:
# product_search_engine: Object
set_search_engine(product_search_engine)

# Parameters:
# attribute: String
add_attribute(attribute)
```

## PriceCalculator

Responsible for calculating and return the total price.

Public Methods: 

```ruby 
# Parameters:
# cart:  Array of Hashes

# Return: string
# calculate_total_price
```

## ShoppingCartFactory

# Parameters: 
# cart: Array of Hashes

Responsible for update the cart items orchestrating the ShoppingCart and the ProductSearchEngine objects.

Public Methods: 

```ruby 
# Parameters:
# products: Array of Hashes
# attribute: String
update_shopping_cart(products, attribute)

# Return: Array of Hashes
list_items
```
 
## ShoppingCartSummary

Responsible for format and print the result in the console.

Public Methods: 

```ruby 
# Parameters:
# items: Array of Hashes
print_shopping_cart_summary(items)

# Parameters:
# total_price: String
print_total_price(total_price)
```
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

