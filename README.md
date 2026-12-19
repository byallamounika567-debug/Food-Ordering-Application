
# Food Ordering Application

menu = {
    1: ("Pizza", 150),
    2: ("Burger", 100),
    3: ("Biryani", 180),
    4: ("Fried Rice", 120),
    5: ("Ice Cream", 80)
}

cart = []
total = 0

print("===== FOOD ORDERING APPLICATION =====")

while True:
    print("\nAvailable Food Menu")

    for key, value in menu.items():
        print(f"{key}. {value[0]} - Rs.{value[1]}")

    print("6. Finish Order")

    choice = int(input("\nEnter your choice: "))

    if choice == 6:
        break

    if choice in menu:
        quantity = int(input("Enter quantity: "))

        if quantity <= 0:
            print("Please enter a valid quantity.")
            continue

        name, price = menu[choice]
        amount = price * quantity

        cart.append((name, quantity, amount))
        total += amount

        print(name, "added to your cart!")

    else:
        print("Invalid choice!")

print("\n======= FINAL BILL =======")

for name, quantity, amount in cart:
    print(f"{name} x {quantity} = Rs.{amount}")

print("--------------------------")
print("Total Amount: Rs.", total)
print("Thank you for ordering!")
