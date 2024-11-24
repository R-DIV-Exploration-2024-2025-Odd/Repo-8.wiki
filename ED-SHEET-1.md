class ElectroMechanicalSignBoard:
    def __init__(self, thickness, length, breadth, materials, budget):
        self.thickness = thickness  # in cm
        self.length = length  # in feet
        self.breadth = breadth  # in feet
        self.materials = materials  # list of materials used
        self.budget = budget  # budget in currency
        self.schemes_displayed = 3  # maximum schemes displayed at a time
        self.is_portable = True
        self.is_durable = True
        self.is_weatherproof = True
        self.requires_lighting = True
        self.is_time_dependent = True
        self.speakers_used = True
        self.is_rotatable = True

    def display_board_info(self):
        print(f"Sign Board Dimensions: Thickness = {self.thickness} cm, Length = {self.length} ft, Breadth = {self.breadth} ft")
        print(f"Materials Used: {', '.join(self.materials)}")
        print(f"Budget: ${self.budget}")
        print(f"Can Display {self.schemes_displayed} Schemes at a Time")
        print(f"Portable: {self.is_portable}")
        print(f"Durable: {self.is_durable}")
        print(f"Weather Resistant: {self.is_weatherproof}")
        print(f"Requires Lighting: {self.requires_lighting}")
        print(f"Time Dependent: {self.is_time_dependent}")
        print(f"Speakers Used for Advertising: {self.speakers_used}")
        print(f"Rotatable: {self.is_rotatable}")

    def perform_advertising_task(self):
        # Placeholder for advertising logic
        print("Performing advertising task... Displaying schemes.")

# Create an instance of the ElectroMechanicalSignBoard with provided parameters
sign_board = ElectroMechanicalSignBoard(
    thickness=5,          # Thickness in cm
    length=1,             # Length in feet
    breadth=1,            # Breadth in feet
    materials=["Aluminum", "PVC", "Acrylic"],  # List of materials
    budget=3000           # Budget in currency
)

# Display information about the sign board
sign_board.display_board_info()

# Perform the advertising task
sign_board.perform_advertising_task()
