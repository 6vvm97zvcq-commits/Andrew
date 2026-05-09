# Andrew

[assignment.py](https://github.com/user-attachments/files/27560328/assignment.py)
# Library Management and Energy Monitoring System

library_records = []

ENERGY_RATE = 0.25

def calculate_fine(days_late):
    if days_late <= 7:
        return 0
    else:
        return (days_late - 7) * 2

def calculate_energy_cost(units):
    return units * ENERGY_RATE

def add_library_record():
    print("\n--- ADD LIBRARY RECORD ---")

    student_name = input("Enter student name: ")
    book_title = input("Enter book title: ")
    days_late = int(input("Enter days late: "))

    fine = calculate_fine(days_late)

    record = {
        "student": student_name,
        "book": book_title,
        "days_late": days_late,
        "fine": fine
    }

    library_records.append(record)

    print("Record added successfully.")

def monitor_energy():
    print("\n--- ENERGY MONITORING ---")

    room_name = input("Enter room name: ")
    units_used = float(input("Enter energy used (kWh): "))

    cost = calculate_energy_cost(units_used)

    print("\nRoom:", room_name)
    print("Energy Used:", units_used, "kWh")
    print("Estimated Cost: $", round(cost, 2))

    if units_used > 100:
        print("Warning: High energy consumption detected.")
    else:
        print("Energy consumption is normal.")

def display_records():
    print("\n--- LIBRARY RECORDS ---")

    if len(library_records) == 0:
        print("No records found.")
    else:
        for record in library_records:
            print("\nStudent:", record["student"])
            print("Book:", record["book"])
            print("Days Late:", record["days_late"])
            print("Fine: $", record["fine"])

while True:
    print("\n====== MAIN MENU ======")
    print("1. Add Library Record")
    print("2. Monitor Energy Usage")
    print("3. Display Records")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_library_record()

    elif choice == "2":
        monitor_energy()

    elif choice == "3":
        display_records()

    elif choice == "4":
        print("System closed.")
        break

    else:
        print("Invalid option.")
