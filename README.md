import json
from pathlib import Path

DATA_FILE = Path("car_expenses.json")

CATEGORIES = [
    "Fuel",
    "Repair",
    "Insurance",
    "Service",
    "Other"
]

def load_data():
    if DATA_FILE.exists():
        try:
            return json.loads(DATA_FILE.read_text(encoding="utf-8"))
        except json.JSONDecodeError:
            return []
    return []

def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def add_expense(data):
    print("\nCategories:")

    for index, category in enumerate(CATEGORIES, 1):
        print(f"{index}. {category}")

    try:
        choice = int(input("Select category: "))

        if choice < 1 or choice > len(CATEGORIES):
            print("Invalid category.")
            return

        amount = float(input("Expense amount: "))

        if amount <= 0:
            print("Amount must be positive.")
            return

        date = input("Date (YYYY-MM-DD): ").strip()

        data.append({
            "category": CATEGORIES[choice - 1],
            "amount": amount,
            "date": date
        })

        save_data(data)
        print("Expense saved successfully.")

    except ValueError:
        print("Invalid input.")

def show_report(data):
    if not data:
        print("No expenses recorded.")
        return

    totals = {category: 0 for category in CATEGORIES}

    for item in data:
        totals[item["category"]] += item["amount"]

    total = sum(totals.values())

    print("\n--- Car Expense Report ---")

    for category, amount in totals.items():
        print(f"{category}: {amount:.2f}")

    print(f"\nTotal expenses: {total:.2f}")

    highest = max(totals, key=totals.get)
    print(f"Highest expense category: {highest}")

def main():
    data = load_data()

    while True:
        print("\n1. Add expense")
        print("2. Show report")
        print("3. Exit")

        choice = input("Choose: ")

        if choice == "1":
            add_expense(data)
        elif choice == "2":
            show_report(data)
        elif choice == "3":
            break
        else:
            print("Invalid choice.")

if __name__ == "__main__":
    main()
