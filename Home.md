# Laptop Shop Management System
The `Laptop Shop Management System` is a command-line interface program designed to manage laptop inventory, sell and purchase laptops.

The program allows users to display available laptops, sell a laptop, purchase a laptop, and exit the program. It keeps track of the inventory of laptops using a PDF file and updates the inventory in real-time as the user performs actions such as selling or purchasing laptops.
### Dependencies
The following dependencies are required to run the program:

* `datetime`
* `os`
* `tabulate`
* `reportlab`
* `PyPDF2`

The `datetime` module is used to get the current date and time for invoices. The `os` module is used to handle file I/O operations. The `tabulate` module is used to display the list of laptops in a tabular format. The `reportlab` module is used to generate the PDF invoices. The `PyPDF2` module is used to read and write the PDF inventory file.

### Program Structure
The program is structured into several functions that handle specific tasks:

1. `main()`: This function is the entry point of the program. It displays the menu options and calls the appropriate function based on the user's choice.

2. `read_inventory_file(file_path)`: This function reads the PDF inventory file and returns a list of dictionaries containing the laptop information.

3. `write_inventory_file(file_path, laptops)`: This function writes the updated laptop information to the inventory file.

4. `display_laptops(laptops)`: This function displays the available laptops in a tabular format.

5. `sell_laptop(laptops)`: This function handles the selling of laptops.

6. `purchase_laptop(laptops)`: This function handles the purchasing of laptops.
### Usage
To use the program, download the code and install the dependencies listed above.

The inventory is stored in a PDF file called `inventory.pdf`. This file must be present in the same directory as the code.

To run the program, open a terminal or command prompt, navigate to the directory where the code is saved and run the following command:
```bash
python Laptop_shope_management_system.py
```
This will launch the program and display the menu options. Follow the on-screen prompts to manage the laptop inventory.
### Limitations
The program has a few limitations that could be improved in future versions:
1. The program assumes that the inventory is stored in a PDF file. This limits the portability of the program and could be improved by allowing the user to specify the file format.

2. The program does not handle errors that may occur during file I/O operations. This could be improved by implementing error handling to provide more meaningful feedback to the user.

3. The program does not handle cases where two users try to access the inventory file simultaneously. This could result in data corruption or loss and could be improved by implementing a locking mechanism to prevent concurrent access to the file.
### Conclusion
The `Laptop Shop Management System` is a simple program designed to manage laptop inventory, sell and purchase laptops. Although it has a few limitations, it serves as a good starting point for developing more sophisticated inventory management systems.