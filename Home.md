
## ProductSearchEngine

Responsible for searching for products based on the product-type and options.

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

```ruby 
# Parameters: 
# cart: Array of Hashes
```
Responsible for updating and showing the cart items.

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

Responsible for calculating and returning the total price.

Public Methods: 

```ruby 
# Parameters:
# cart:  Array of Hashes
# Return: string

calculate_total_price(cart)
```

## ShoppingCartFactory(cart)

```ruby
# Parameters: 
# cart: Array of Hashes
```
Responsible for updating the cart items orchestrating the ShoppingCart and the ProductSearchEngine objects.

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

Responsible for formating and printing the result in the console.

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

Responsible for validating and parsing JSON Files. 

Note: It does not validate the JSON Files schema.

Public Methods: 

```ruby 
# Parameters:
# file_path: String
# Return: Array of Hashes

process!(file_path)
```

