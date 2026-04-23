# EverShop API Automation Testing

This is a simple API automation testing project using:

- Postman
- JavaScript
- Newman
- GitHub Actions

## Project Structure

```text
.
|-- collections/
|   `-- evershop_collection.json
|-- environments/
|   `-- evershop_env.json
|-- .github/
|   `-- workflows/
|       `-- api-tests.yml
|-- package.json
|-- .gitignore
`-- README.md
```

## Important Files

- `collections/evershop_collection.json`
  Main Postman collection

- `environments/evershop_env.json`
  Environment variables

- `.github/workflows/api-tests.yml`
  GitHub Actions CI/CD pipeline

- `package.json`
  Contains Newman run commands

## What This Project Tests

This project automates:

1. Create customer
2. Login customer
3. Get products
4. Select product dynamically
5. Add to cart
6. Check cart
7. Increase quantity
8. Validate quantity
9. Run negative test cases

## Tools Used

- Postman
- JavaScript
- Newman
- GitHub Actions

## Run In Postman

1. Import `collections/evershop_collection.json`
2. Import `environments/evershop_env.json`
3. Select environment
4. Run collection

## Run In Terminal

Install dependencies:

```bash
npm install --legacy-peer-deps
```

Run tests:

```bash
npm test
```

Run tests with HTML report:

```bash
npm run test:html
```

## CI/CD

GitHub Actions pipeline:

- runs on `push`
- runs on `pull_request`
- installs Node.js
- installs Newman
- runs the collection
- uploads HTML report
- fails if any test fails

## Note

The EverShop public demo may behave inconsistently. The collection is adjusted to handle known live-demo issues without hiding real failures.
