import openpyxl
from openpyxl.styles import Font, Alignment

# Create a new workbook
wb = openpyxl.Workbook()

# Select the active worksheet
ws = wb.active
ws.title = "Team Tasks and Pugh Chart"

# Data for the worksheet
team_data = [
    ["TEAM Number -", "TEAM Number -", "TEAM Number -", "TEAM Number -"],
    ["", "", "", ""],
    ["Task 1- Assign weights to the objectives", "Task 1- Assign weights to the objectives", "Task 1- Assign weights to the objectives", "Task 1- Assign weights to the objectives"],
    ["Objectives", "Weights", "Objectives", "Weights", "Objectives", "Weights", "Objectives", ""],
    ["portability", 9, "portability", 10, "portability", 10, "portability", ""],
    ["cost", 8, "cost", 9, "cost", 9, "cost", ""],
    ["material resistant", 10, "material resistant", 11, "material resistant", 11, "material resistant", ""],
    ["lighting", 6, "lighting", 7, "lighting", 7, "lighting", ""],
    ["captivating", 7, "captivating", 8, "captivating", 8, "captivating", ""],
    ["", "Allocate", "", "Allocate", "", "Allocate", "", "Allocate"],
    ["Task 2 : Write Pugh chart for the 4 alternative designs shown in figures",
     "Task 2 : Write Pugh chart for the 4 alternative designs shown in figures",
     "Task 2 : Write Pugh chart for the 4 alternative designs shown in figures",
     "Task 2 : Write Pugh chart for the 4 alternative designs shown in figures"],
]

design_data = [
    ["Design Objectives", "Weights", "Design 1", "Design 2", "Design 3", "Design 4"],
    ["Portability", 9, "datum", "p", "-", "-"],
    ["Cost", 8, "datum", "-", "p", "p"],
    ["Material Resistant", 10, "datum", "-", "-", "pp"],
    ["Lighting", 6, "datum", "p", "p", "p"],
    ["Captivating", 7, "datum", "-", "pp", "pp"],
    ["Score(+)", "", "", 15, 28, 48],
    ["Score(-)", "", "", 25, 19, 9],
    ["Total", "", "", -10, 9, 39],
]

# Add team data to the worksheet
for row_idx, row_data in enumerate(team_data, start=1):
    for col_idx, value in enumerate(row_data, start=1):
        ws.cell(row=row_idx, column=col_idx, value=value)

# Add design data to the worksheet
start_row = len(team_data) + 2
for row_idx, row_data in enumerate(design_data, start=start_row):
    for col_idx, value in enumerate(row_data, start=1):
        ws.cell(row=row_idx, column=col_idx, value=value)

# Format headers
header_font = Font(bold=True)
center_alignment = Alignment(horizontal="center", vertical="center")

for col in range(1, 8):
    ws.cell(row=3, column=col).font = header_font
    ws.cell(row=3, column=col).alignment = center_alignment

# Save the workbook
wb.save("team_task_pugh_chart.xlsx")
print("Worksheet created and saved as 'team_task_pugh_chart.xlsx'")
