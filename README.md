# China Product Importer

## Overview
The China Product Importer is a web application designed to automatically import products from major Chinese online stores such as Taobao, 1688, Alibaba, and JD.com. The application retrieves essential product information including names, descriptions, images, and prices, and provides a user-friendly interface for customers to browse and order products.

## Features
- **Product Importing**: Automatically imports product data from various Chinese online stores.
- **Pricing Algorithm**: Implements a dynamic pricing algorithm that adjusts product prices based on predefined criteria.
- **Customer Registration**: Allows users to register with their details and manage their accounts.
- **Order Management**: Facilitates order placement and tracking for customers.
- **Admin Panel**: Provides administrative functionalities for managing products, orders, and categories.
- **Responsive Design**: Ensures a seamless experience across devices, including mobile and desktop.

## Project Structure
```
china-product-importer
├── src
│   ├── api
│   │   ├── productImporter.ts
│   │   ├── pricingAlgorithm.ts
│   │   ├── customer.ts
│   │   ├── order.ts
│   │   └── admin.ts
│   ├── components
│   │   ├── ProductList.tsx
│   │   ├── ProductDetail.tsx
│   │   ├── RegistrationForm.tsx
│   │   ├── OrderForm.tsx
│   │   ├── AdminPanel.tsx
│   │   └── Navbar.tsx
│   ├── pages
│   │   ├── Home.tsx
│   │   ├── Products.tsx
│   │   ├── Register.tsx
│   │   ├── Orders.tsx
│   │   └── Admin.tsx
│   ├── styles
│   │   └── main.css
│   ├── utils
│   │   └── fetchHelpers.ts
│   └── types
│       └── index.ts
├── public
│   └── index.html
├── package.json
├── tsconfig.json
└── README.md
```

## Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```
   cd china-product-importer
   ```
3. Install the dependencies:
   ```
   npm install
   ```

## Usage
To start the application, run:
```
npm start
```
This will launch the application in your default web browser.

## Contributing
Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.