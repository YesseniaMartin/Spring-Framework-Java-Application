<strong>** DO NOT DISTRIBUTE OR PUBLICLY POST SOLUTIONS TO THESE LABS. MAKE ALL FORKS OF THIS REPOSITORY WITH SOLUTION CODE PRIVATE. PLEASE REFER TO THE STUDENT CODE OF CONDUCT AND ETHICAL EXPECTATIONS FOR COLLEGE OF INFORMATION TECHNOLOGY STUDENTS FOR SPECIFICS. ** </strong>

# WESTERN GOVERNORS UNIVERSITY 
## D287 – JAVA FRAMEWORKS

#### The prompt: 
C.  Customize the HTML user interface for your customer’s application. The user interface should include the shop name, the product names, and the names of the parts.
#### File Name: 
mainscreen.html file 
#### Line Number: 
Line 14, 19, 21, 53
#### Changes: 
Changed the title "Shop" name to "My Computer Hardware Shop". Changed the header h1 name from "Shop" to "Computer Hardware Shop". 
Changed name h2 from "Parts" to "PCs Parts". I also changed "Products" to "PCs Products",

Note: Do not remove any elements that were included in the screen. You may add any additional elements you would like or any images, colors, and styles, although it is not required.
#### The prompt:
D.  Add an “About” page to the application to describe your chosen customer’s company to web viewers and include navigation to and from the “About” page and the main screen.
#### File Name:
mainscreen.html, about.html, and AboutController.java file
#### Line Number:
Line 19 - 21
#### Changes:
Added an About link to the navigation bar in mainscreen.html file and created the About page along with the corresponding AboutController.java file.

#### The prompt:
E.  Add a sample inventory appropriate for your chosen store to the application. You should have five parts and five products in your sample inventory and should not overwrite existing data in the database.
#### File Name:
mainscreen.html file
#### Line Number:
No lines added
#### Changes:
I added five parts and five products sample inventory for the computer hardware shop.
Parts: CPU, Motherboard, RAM, GPU, Power Supply Unit, Storage Drives
Products: Prebuilt Desktop PCs, Laptops, Gaming & Entertainment, Storage Products, Bundled Kits, Accessories & Peripherals

Note: Make sure the sample inventory is added only when both the part and product lists are empty. When adding the sample inventory appropriate for the store, the inventory is stored in a set so duplicate items cannot be added to your products. When duplicate items are added, make a “multi-pack” part.

#### The prompt:
F.  Add a “Buy Now” button to your product list. Your “Buy Now” button must meet each of the following parameters:
•  The “Buy Now” button must be next to the buttons that update and delete products.
• The button should decrement the inventory of that product by one. It should not affect the inventory of any of the associated parts.
•  Display a message that indicates the success or failure of a purchase.
#### File Name:
mainscreen.html and MainScreenController.java file
#### Line Number:
Line  88 - 89, 17 - 19, 56 - 75
#### Changes:
Added a “Buy Now” button next to the Update and Delete buttons. Added a div to display success and failure messages at the top of the main screen page. 
I also added a GetMapping for the /buyProduct method in the MainScreenController.

#### The prompt:
G.  Modify the parts to track maximum and minimum inventory by doing the following:
•  Add additional fields to the part entity for maximum and minimum inventory.
•  Modify the sample inventory to include the maximum and minimum fields.
•  Add to the InhousePartForm and OutsourcedPartForm forms additional text inputs for the inventory so the user can set the maximum and minimum values.
•  Rename the file the persistent storage is saved to.
•  Modify the code to enforce that the inventory is between or at the minimum and maximum value.
#### File Name:
Part.java file, InhousePartForm.html, OutsourcePartForm.html, BootStrapData.java, application.properties file, AddInhousePartController.java, AddOutsourcedPartController
#### Line Number:
Line 32 - 37, 58 - 76, and 117 - 122
Line 25 - 27
Line 26 -29
Line 60 - 62
Line 6
Line 45 - 61
Line 46 - 62

#### Changes:
Added maximum and minimum inventory fields, along with constructors, getters, and setters, to the Part entity.
Updated InhousePartForm.html by adding p and input tags after the Inventory field to capture minimum and maximum values.
Updated OutsourcedPartForm.html by adding p and input tags after the Inventory field to capture minimum and maximum values.
Added getMaxInv, getMinInv, setMinInv, and setMaxInv methods to support the new inventory fields.
Modified the application.properties file to rename the database.
Enforced inventory constraints by ensuring the inventory value is between (or equal to) the minimum and maximum values using conditional checks in the PostMapping methods of both AddInhousePartController and AddOutsourcedPartController.

#### The prompt:
H.  Add validation for between or at the maximum and minimum fields. The validation must include the following:
•  Display error messages for low inventory when adding and updating parts if the inventory is less than the minimum number of parts.
•  Display error messages for low inventory when adding and updating products lowers the part inventory below the minimum.
•  Display error messages when adding and updating parts if the inventory is greater than the maximum.
#### File Name:
AddInhousePartController.java, AddOutsourcedPartController, enufPartsValidator.java, ValidEnufParts.java
#### Line Number:
Line 45 - 60 and 49 and 58
Line 35 - 43
Line 20
#### Changes:
Added validation checks for minimum and maximum inventory values in both AddInhousePartController and AddOutsourcedPartController.
Updated the isValid method in EnufPartsValidator.java to ensure parts do not fall below the minimum inventory level.
Revised the error message in ValidEnufParts.java to display “Cannot add or update product…”, ensuring the message appears correctly during both add and update operations.

#### The prompt:
I.  Add at least two unit tests for the maximum and minimum fields to the PartTest class in the test package.
#### File Name:
PartTest.java file
#### Line Number:
Line 139 - 178
#### Changes:
Unit tests were added to the PartTest class to verify the minimum and maximum inventory fields.

#### The prompt:
J.  Remove the class files for any unused validators in order to clean your code.
#### File Name:
DeletePartValidator.java file
#### Line Number:
No line the file was deleted
#### Changes:
Used the IntelliJ's Find Usage tool to delete the file in the validator folder DeletePartValidator.java file not being used. 