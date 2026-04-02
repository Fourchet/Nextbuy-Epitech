# NextBuy Project

## Installation and Usage (Simple)
If you simply wish to try our notebook and don't need to update the dataset, follow this version of the installation and usage guide.

### Step 1: Download files

- Clone the repository
- Import your csv files into a path `datasets-project/datasets/{csvfiles.csv}`
- the files should get the same name as written here and exact columns:
	- `aisles.csv` -> aisle_id(Aisle's unique identifier), aisle(Aisle's name)
	- `departments.csv` -> department_id(Department's unique identifier), department(Department's name)
	- `order_products.csv`-> order_id(Order's unique identifier), product_id, add_to_cart_order (Product's order position in the cart (1 = first added)), reordered(Binary flag (1 = already ordered before, 0 = first time ordered))
	- `orders.csv` -> order_id(Order's unique identifier), user_id(User's unique identifier), order_number(User's order sequence number (1 = first order)), order_dow(Order's day of week (0 = Sunday)), order_hour_of_day(Order's hour of the day (0-23)), days_since_prior_order
	- `products.csv` -> product_id(Product's unique identifier), product_name(Product's name), aisle_id, department_id

Or just download our own csv files and put them in the path `datasets-project/datasets/{csvfiles.csv}` : https://drive.google.com/drive/folders/1ACpJxKrmsWZRo9jmSRs95eCHJmO8h_iD?usp=drive_link


### Step 2: Create the Python Virtual Environment 
- Create the environnement by running `python3 -m venv ./venv`
- Activate the environment by running `source ./venv/bin/activate`
- In running our notebook , it will install dependencies


## Installation and Usage (Advanced)
If you wish to use our notebook actively and need to update the dataset then follow this version of the installation and usage guide.

### Step 1: Download files
- Clone the repository
- Bring your own `aisles.csv, departments.csv, order_products.csv, orders.csv, products.csv` (name case sensitive and with all exact columns), in the exact path `datasets-project/datasets`  

### Step 2: Create the Python Virtual Environment 
- Create the environnement by running `python3 -m venv ./venv`
- Activate the environment by running `source ./venv/bin/activate`
- In running our notebook , it will install dependencies


### Final step (no matter if it is a simple and advanced method)

- Run `notebook.ipynb` , to see all graphs and use the two predictive models