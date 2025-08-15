# Discount Calculator README

## Overview
This Python script contains a `calculate_discount` function that determines the final price of an item after applying a discount. The discount is only applied if it meets or exceeds 20%. The script also includes an interactive program that prompts users for input and displays the calculated price.

## Features
- **Discount Calculation**: Applies discounts only when 20% or higher
- **Interactive Interface**: Takes user input for price and discount percentage
- **Clear Output**: Shows either discounted price or original price with explanation
- **Error Handling**: Uses float conversion for numeric input

## Function Definition
```python
def calculate_discount(price, discount_percent):
    """
    Calculates the final price after applying a discount.
    If the discount is less than 20%, returns the original price.
    
    Parameters:
    price (float): Original price of the item
    discount_percent (float): Discount percentage to apply
    
    Returns:
    float: Final price after discount (if applicable)
    """
    if discount_percent >= 20:
        discount_amount = (discount_percent / 100) * price
        return price - discount_amount
    else:
        return price
```

## How to Use
1. Run the script in a Python environment
2. Enter the original price when prompted
3. Enter the discount percentage when prompted
4. View the result:
   - If discount ≥ 20%: Shows discounted price
   - If discount < 20%: Shows original price

## Example Outputs
### Case 1: Valid discount (25%)
```
Enter the original price of the item: 1000
Enter the discount percentage: 25
The final price after 25.0% discount is: 750.0
```

### Case 2: Low discount (15%)
```
Enter the original price of the item: 1000
Enter the discount percentage: 15
No discount applied. The original price is: 1000.0
```

## Code Structure
1. **Function Definition**: The discount calculation logic
2. **User Input Section**: 
   - Prompts for original price (`float` input)
   - Prompts for discount percentage (`float` input)
3. **Result Handling**:
   - Checks if discount meets threshold
   - Prints appropriate message with calculated price

## Requirements
- Python 3.x

## Usage Notes
- Enter numeric values only (decimals accepted)
- Negative values will produce unexpected results
- Program exits after displaying the result
