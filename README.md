class MenuItem:

    def __init__(self, code, name, price, available_qty):
        self.code = str(code).strip()
        self.name = str(name).strip()
        self.price = price
        self.available_qty = available_qty

    def is_valid(self):
        if self.code == "":
            print("Item code cannot be empty.")
            return False
        if self.name == "":
            print("Item name cannot be empty.")
            return False
        if self.price <= 0:
            print("Price must be greater than 0.")
            return False
        if self.available_qty < 0:
            print("Available quantity cannot be negative.")
            return False
        return True

    def set_price(self, new_price):
        if new_price <= 0:
            print("Price must be greater than 0.")
            return False
        self.price = new_price
        return True

    def has_stock(self, qty):
        return qty > 0 and self.available_qty >= qty

    def reduce_stock(self, qty):
        if qty <= 0:
            print("Quantity must be at least 1.")
            return False
        if qty > self.available_qty:
            print(f"Not enough stock for {self.code}: only {self.available_qty} left.")
            return False
        self.available_qty -= qty
        return True

    def add_stock(self, qty):
        if qty <= 0:
            print("Quantity must be at least 1.")
            return False
        self.available_qty += qty
        return True

    def __str__(self):
        return f"{self.code} {self.name} {self.price:.2f} stock: {self.available_qty}"
class Menu:

    def __init__(self):
        self.items = {}

    def add_item(self, item):
        if not item.is_valid():
            return False
        if item.code in self.items:
            print(f"An item with code {item.code} already exists.")
            return False
        self.items[item.code] = item
        return True

    def find_item(self, code):
        code = str(code).strip()
        if code in self.items:
            return self.items[code]
        return None

    def change_price(self, code, new_price):
        item = self.find_item(code)
        if item is None:
            print(f"No item with code {code}.")
            return False
        return item.set_price(new_price)

    def get_all_items(self):
        return list(self.items.values())

    def show_menu(self):
        if len(self.items) == 0:
            print("The menu is empty.")
            return
        for item in self.items.values():
            print(item)
        
class Order :
