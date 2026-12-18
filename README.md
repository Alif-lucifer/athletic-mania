# Athletic Mania

Athletic Mania is a website for an online sports shop. It sells football, cricket, basketball, badminton and fitness items, plus football team jerseys. Users can add products to a shopping cart, and the cart works out the total price with a 10% discount.

**Live site:** [ephemeral-gaufre-3be3b6.netlify.app](https://ephemeral-gaufre-3be3b6.netlify.app/)

## Pages

| Page | File | What it shows |
|---|---|---|
| Home | `index.html` | A welcome section and the 4 top-selling products |
| Products | `products.html` | All 9 products and the shopping cart |
| Contact Us | `contact.html` | A message form and the store's contact details |

## Products

| Product | Price |
|---|---|
| Football | Tk 1,500 |
| Basketball | Tk 1,500 |
| Badminton Racket | Tk 1,800 |
| Dumbbell Set | Tk 2,200 |
| Cricket Bat | Tk 2,500 |
| Portugal Jersey | Tk 3,000 |
| Argentina Jersey | Tk 3,500 |
| Running Shoes | Tk 3,500 |
| Brazil Jersey | Tk 4,000 |

## Features

- **Add to Cart** button on every product
- Cart counter that shows how many items are in the cart
- **Show Cart** button that opens and closes the cart details
- The cart lists each product with its price, quantity and subtotal, for example "Football - Tk 1500 x 2 = Tk 3000"
- Shows the total price, a 10% discount and the final price to pay
- **Clear Cart** button that empties the cart
- A message when the cart is empty
- Buttons on the Home page that go to the Products and Contact pages

## How the cart works

1. Each product has its own variable that counts how many have been added, starting at 0.
2. When the user clicks **Add to Cart**, the `addToCart()` function adds 1 to that product's count.
3. `updateCart()` multiplies each count by its price and adds them up to get the total.
4. It takes 10% off the total and shows the final price.
5. `clearCart()` sets every count back to 0.

## Tools used

- HTML
- CSS
- JavaScript

## Files

```
Athletic-Mania/
├── index.html      home page
├── products.html   products and shopping cart
├── contact.html    contact form and store information
├── style.css       layout, colors and product cards
├── script.js       cart functions
└── images/         product photos
```

## How to run

1. Download or clone this repository.
2. Open `index.html` in a web browser.

No installation is needed.

## Note

This is a student project made for learning purposes. Athletic Mania is not a real shop, and no real orders or payments are made.
