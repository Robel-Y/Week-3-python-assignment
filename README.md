# Discount Calculator Program

This Python program calculates the final price of an item after applying a discount, based on the original price and discount percentage entered by the user. If the discount is 20% or higher, the discount is applied; otherwise, the original price remains.

---

## Features

- **Input**: Prompts the user to input the **original price** of an item and the **discount percentage**.
- **Discount Logic**: Applies the discount if it's 20% or higher.
- **Output**: Displays the final price after applying the discount or informs the user that no discount is applied.

---

## Requirements

This script requires **Python 3** to be installed on your system. It was written and tested with Python 3.

---

## How It Works

1. **User Input**: The program first prompts the user to enter the **original price** of the item and the **discount percentage**.
2. **Discount Calculation**: 
   - If the discount percentage is **20% or higher**, the program calculates the discount amount and subtracts it from the original price to get the final price.
   - If the discount is **less than 20%**, the program returns the original price.
3. **Output**: The program prints out the final price with or without the discount based on the conditions.

---

## Code Explanation

Below is the Python code for the **Discount Calculator** program.

```python
def calculate_discount(price, discount_percent):
    # Check if the discount is 20% or higher
    if discount_percent >= 20:
        # Apply the discount
        discount_amount = price * (discount_percent / 100)
        final_price = price - discount_amount
        return final_price
    else:
        # No discount applied, return the original price
        return price

# Prompt the user for the price and discount percentage
original_price = float(input("Enter the original price of the item: $"))
discount_percent = float(input("Enter the discount percentage: "))

# Calculate the final price after applying the discount
final_price = calculate_discount(original_price, discount_percent)

# Print the final price
if discount_percent >= 20:
    print(f"The final price after applying the discount is: ${final_price:.2f}")
else:
    print(f"No discount applied. The original price is: ${final_price:.2f}")
