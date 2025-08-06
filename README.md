# Shopper E-Commerce Backend

RESTful API server for the Shopper full-stack e-commerce platform.

## Features

- User authentication (JWT)
- Product management (CRUD)
- Cart management
- Category and collection endpoints
- Image upload for products

## Tech Stack

- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Authentication:** JWT
- **File Uploads:** Multer

## Getting Started

### Prerequisites

- Node.js (>=14)
- npm
- MongoDB database

### Installation

```bash
git clone https://github.com/Areeb22297/shopper-e-com-backend.git
cd shopper-e-com-backend
npm install
```

### Configuration

Create a `.env` file in the root directory:

```
MONGO_URI=your_mongodb_connection_string
PORT=4000
```

### Running the Server

```bash
npm start
```

Server runs on [http://localhost:4000](http://localhost:4000) by default.

## API Endpoints

- `/signup` - Register new user
- `/login` - User login
- `/allproducts` - Get all products
- `/addproduct` - Add product (admin)
- `/removeproduct` - Remove product (admin)
- `/addtocart` - Add item to cart
- `/removefromcart` - Remove item from cart
- `/getcart` - Get user's cart
- `/upload` - Upload product image

## Folder Structure

- `index.js`: Main server file
- `package.json`: Dependencies and scripts

## License

MIT

## Acknowledgements

- [Express](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/)
