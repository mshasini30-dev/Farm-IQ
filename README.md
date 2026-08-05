# ==========================
# FARM IQ MANAGEMENT SYSTEM
# ==========================

crops = []

def add_crop():
    print("\n--- Add Crop ---")
    name = input("Enter Crop Name: ")
    area = float(input("Enter Area (Acres): "))
    season = input("Enter Season: ")
    fertilizer = input("Enter Fertilizer Used: ")
    expected_yield = float(input("Enter Expected Yield (Quintals): "))

    crop = {
        "Name": name,
        "Area": area,
        "Season": season,
        "Fertilizer": fertilizer,
        "Yield": expected_yield
    }

    crops.append(crop)
    print("Crop added successfully!")

def view_crops():
    if len(crops) == 0:
        print("\nNo crop records available.")
        return

    print("\n------ Crop Records ------")
    for i, crop in enumerate(crops, start=1):
        print(f"\nRecord {i}")
        print("Crop Name      :", crop["Name"])
        print("Area (Acres)   :", crop["Area"])
        print("Season         :", crop["Season"])
        print("Fertilizer     :", crop["Fertilizer"])
        print("Expected Yield :", crop["Yield"], "Quintals")

def search_crop():
    name = input("\nEnter Crop Name to Search: ")

    found = False
    for crop in crops:
        if crop["Name"].lower() == name.lower():
            print("\nCrop Found")
            print(crop)
            found = True
            break

    if not found:
        print("Crop not found.")

def update_crop():
    name = input("\nEnter Crop Name to Update: ")

    for crop in crops:
        if crop["Name"].lower() == name.lower():
            crop["Area"] = float(input("Enter New Area: "))
            crop["Season"] = input("Enter New Season: ")
            crop["Fertilizer"] = input("Enter New Fertilizer: ")
            crop["Yield"] = float(input("Enter New Expected Yield: "))
            print("Record updated successfully!")
            return

    print("Crop not found.")

def delete_crop():
    name = input("\nEnter Crop Name to Delete: ")

    for crop in crops:
        if crop["Name"].lower() == name.lower():
            crops.remove(crop)
            print("Crop deleted successfully!")
            return

    print("Crop not found.")

def total_area():
    total = 0
    for crop in crops:
        total += crop["Area"]

    print("\nTotal Farm Area:", total, "Acres")

while True:
    print("\n============================")
    print("      FARM IQ SYSTEM")
    print("============================")
    print("1. Add Crop")
    print("2. View Crops")
    print("3. Search Crop")
    print("4. Update Crop")
    print("5. Delete Crop")
    print("6. Total Farm Area")
    print("7. Exit")

    choice = input("Enter Your Choice: ")

    if choice == "1":
        add_crop()
    elif choice == "2":
        view_crops()
    elif choice == "3":
        search_crop()
    elif choice == "4":
        update_crop()
    elif choice == "5":
        delete_crop()
    elif choice == "6":
        total_area()
    elif choice == "7":
        print("Thank you for using FARM IQ.")
        break
    else:
        print("Invalid Choice! Please try again.")
