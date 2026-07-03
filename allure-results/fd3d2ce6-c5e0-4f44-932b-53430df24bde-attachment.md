# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: purchase.spec.js >> Purchase a product from category Laptops
- Location: tests\purchase.spec.js:53:5

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: page.waitForTimeout: Test timeout of 30000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=e1]:
  - dialog "Place order" [active] [ref=e2]:
    - document [ref=e3]:
      - generic [ref=e4]:
        - generic [ref=e5]:
          - heading "Place order" [level=5] [ref=e6]
          - button "Close" [ref=e7] [cursor=pointer]: ×
        - generic [ref=e9]:
          - generic [ref=e10]: "Total: 3950"
          - generic [ref=e11]:
            - generic [ref=e12]: "Name:"
            - 'textbox "Total: 3950 Name:" [ref=e13]'
          - generic [ref=e14]:
            - generic [ref=e15]: "Country:"
            - textbox "Country:" [ref=e16]
          - generic [ref=e17]:
            - generic [ref=e18]: "City:"
            - textbox "City:" [ref=e19]
          - generic [ref=e20]:
            - generic [ref=e21]: "Credit card:"
            - textbox "Credit card:" [ref=e22]
          - generic [ref=e23]:
            - generic [ref=e24]: "Month:"
            - textbox "Month:" [ref=e25]
          - generic [ref=e26]:
            - generic [ref=e27]: "Year:"
            - textbox "Year:" [ref=e28]
        - generic [ref=e30]:
          - button "Close" [ref=e31]
          - button "Purchase" [ref=e32]
  - text:             
  - navigation [ref=e33]:
    - generic [ref=e34]:
      - link "PRODUCT STORE" [ref=e35] [cursor=pointer]:
        - /url: index.html
        - img [ref=e36]
        - text: PRODUCT STORE
      - list [ref=e38]:
        - listitem [ref=e39]:
          - link "Home (current)" [ref=e40] [cursor=pointer]:
            - /url: index.html
            - text: Home
            - generic [ref=e41]: (current)
        - listitem [ref=e42]:
          - link "Contact" [ref=e43] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=e44]:
          - link "About us" [ref=e45] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=e46]:
          - link "Cart" [ref=e47] [cursor=pointer]:
            - /url: "#"
        - listitem
        - listitem [ref=e48]:
          - link "Log out" [ref=e49] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=e50]:
          - link "Welcome Suchithra" [ref=e51] [cursor=pointer]:
            - /url: "#"
        - listitem
  - generic [ref=e53]:
    - generic [ref=e54]:
      - heading "Products" [level=2] [ref=e55]
      - table [ref=e57]:
        - rowgroup [ref=e58]:
          - row "Pic Title Price x" [ref=e59]:
            - columnheader "Pic" [ref=e60]
            - columnheader "Title" [ref=e61]
            - columnheader "Price" [ref=e62]
            - columnheader "x" [ref=e63]
        - rowgroup [ref=e64]:
          - row "Sony vaio i5 790 Delete" [ref=e65]:
            - cell [ref=e66]:
              - img [ref=e67]
            - cell "Sony vaio i5" [ref=e68]
            - cell "790" [ref=e69]
            - cell "Delete" [ref=e70]:
              - link "Delete" [ref=e71] [cursor=pointer]:
                - /url: "#"
          - row "Samsung galaxy s6 360 Delete" [ref=e72]:
            - cell [ref=e73]:
              - img [ref=e74]
            - cell "Samsung galaxy s6" [ref=e75]
            - cell "360" [ref=e76]
            - cell "Delete" [ref=e77]:
              - link "Delete" [ref=e78] [cursor=pointer]:
                - /url: "#"
          - row "MacBook air 700 Delete" [ref=e79]:
            - cell [ref=e80]:
              - img [ref=e81]
            - cell "MacBook air" [ref=e82]
            - cell "700" [ref=e83]
            - cell "Delete" [ref=e84]:
              - link "Delete" [ref=e85] [cursor=pointer]:
                - /url: "#"
          - row "Nokia lumia 1520 820 Delete" [ref=e86]:
            - cell [ref=e87]:
              - img [ref=e88]
            - cell "Nokia lumia 1520" [ref=e89]
            - cell "820" [ref=e90]
            - cell "Delete" [ref=e91]:
              - link "Delete" [ref=e92] [cursor=pointer]:
                - /url: "#"
          - row "Nexus 6 650 Delete" [ref=e93]:
            - cell [ref=e94]:
              - img [ref=e95]
            - cell "Nexus 6" [ref=e96]
            - cell "650" [ref=e97]
            - cell "Delete" [ref=e98]:
              - link "Delete" [ref=e99] [cursor=pointer]:
                - /url: "#"
          - row "Apple monitor 24 400 Delete" [ref=e100]:
            - cell [ref=e101]:
              - img [ref=e102]
            - cell "Apple monitor 24" [ref=e103]
            - cell "400" [ref=e104]
            - cell "Delete" [ref=e105]:
              - link "Delete" [ref=e106] [cursor=pointer]:
                - /url: "#"
          - row "ASUS Full HD 230 Delete" [ref=e107]:
            - cell [ref=e108]:
              - img [ref=e109]
            - cell "ASUS Full HD" [ref=e110]
            - cell "230" [ref=e111]
            - cell "Delete" [ref=e112]:
              - link "Delete" [ref=e113] [cursor=pointer]:
                - /url: "#"
    - generic [ref=e114]:
      - heading "Total" [level=2] [ref=e115]
      - heading "3950" [level=3] [ref=e118]
      - button "Place Order" [ref=e119]
  - generic [ref=e121]:
    - generic [ref=e124]:
      - heading "About Us" [level=4] [ref=e125]
      - paragraph [ref=e126]: We believe performance needs to be validated at every stage of the software development cycle and our open source compatible, massively scalable platform makes that a reality.
    - generic [ref=e129]:
      - heading "Get in Touch" [level=4] [ref=e130]
      - paragraph [ref=e131]: "Address: 2390 El Camino Real"
      - paragraph [ref=e132]: "Phone: +440 123456"
      - paragraph [ref=e133]: "Email: demo@blazemeter.com"
    - heading "PRODUCT STORE" [level=4] [ref=e137]:
      - img [ref=e138]
      - text: PRODUCT STORE
  - contentinfo [ref=e139]:
    - paragraph [ref=e140]: Copyright © Product Store
```

# Test source

```ts
  1  | export default class CartPage {
  2  |     constructor(page) {
  3  |         this.page = page;
  4  |         this.placeOrderButton = page.getByRole('button', {name: 'Place Order'});
  5  |         this.name = page.getByRole('textbox', {name: 'Name:'});
  6  |         this.country = page.getByRole('textbox', {name: 'Country:'});
  7  |         this.city = page.getByRole('textbox', {name: 'City:'});
  8  |         this.creditCard = page.getByRole('textbox', {name: 'Credit card:'});
  9  |         this.month = page.getByRole('textbox', {name: 'Month:'});
  10 |         this.year = page.getByRole('textbox', {name: 'Year:'});
  11 |         this.purchaseButton = page.getByRole('button', {name: 'Purchase'});
  12 |         this.confirmButton = page.locator('//button[@class="confirm btn btn-lg btn-primary"]')
  13 |     }
  14 |     async PlaceOrder(name, country, city, creditCard, month, year) {
  15 |         
  16 |         await this.placeOrderButton.click();
> 17 |         await this.page.waitForTimeout(2000);
     |                         ^ Error: page.waitForTimeout: Test timeout of 30000ms exceeded.
  18 |         await this.name.fill(name);
  19 |         await this.country.fill(country);
  20 |         await this.city.fill(city);
  21 |         await this.creditCard.fill(creditCard);
  22 |         await this.month.fill(month);
  23 |         await this.year.fill(year);
  24 |         await this.purchaseButton.click();
  25 |         await this.page.waitForTimeout(2000);
  26 |         await this.confirmButton.click();
  27 |         
  28 |     }
  29 | 
  30 | }
```