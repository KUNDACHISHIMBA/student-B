# Function to add an expense
def add_expense(category, amount, date):
    expense = {
        "category": category,
        "amount": amount,
        "date": date
    }
    expenses.append(expense)
    print(f"Expense added: {expense}")

# Function to update an expense by category
def update_expense(category, new_amount):
    found = False
    for expense in expenses:
        if expense["category"].lower() == category.lower():
            expense["amount"] = new_amount
            print(f"Updated expense: {expense}")
            found = True
            break
    if not found:
        print("Expense category not found.")

# Function to search expenses by category
def search_expenses(category):
    print(f"Searching for expenses in category: {category}")
    matches = [expense for expense in expenses if expense["category"].lower() == category.lower()]
    if matches:
        for match in matches:
            print(match)
    else:
        print("No expenses found for that category.")
# Interactive menu for Student B's part
def menu():
    while True:
        print("\n Menu:")
        print("1. Add Expense")
        print("2. Update Expense")
        print("3. Search Expense")
        print("4. View All Expenses")
        print("5. Exit")

        choice = input("Choose an option (1-5): ")

        if choice == "1":
            category = input("Enter expense category: ")
            amount = int(input("Enter amount: "))
            date = input("Enter date (Year-Month-Date): ")
            add_expense(category, amount, date)

        elif choice == "2":
            category = input("Enter category to update: ")
            new_amount = int(input("Enter new amount: "))
            update_expense(category, new_amount)

        elif choice == "3":
            category = input("Enter category to search: ")
            search_expenses(category)

        elif choice == "4":
            print("All Expenses:")
            for expense in expenses:
                print(expense)

        elif choice == "5":
            print("Exiting Menu.")
            break

        else:
            print("Invalid choice. Please select between 1 and 5.")
