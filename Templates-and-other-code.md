# Templates and other code

Everything used from outside this project, cited in IEEE format.

## Libraries used

All declared in `package.json` and installed from npm. Nothing is loaded from a CDN.

1. React 19.2
2. React DOM 19.2
3. Bootstrap 5.3.8
4. Vite 8.3
5. oxlint 1.81
6. @vitejs/plugin-react 6.1

### Citations

[1] Meta Platforms, Inc., "React," react.dev. [Online]. Available: https://react.dev/.
[Accessed: Oct. 2, 2026].

[2] Bootstrap Team, "Bootstrap 5.3 Documentation," getbootstrap.com. [Online]. Available:
https://getbootstrap.com/docs/5.3/. [Accessed: Oct. 2, 2026].

[3] Bootstrap Team, "Navbar — Bootstrap 5.3," getbootstrap.com. [Online]. Available:
https://getbootstrap.com/docs/5.3/components/navbar/. [Accessed: Oct. 2, 2026].

[4] Bootstrap Team, "Grid system — Bootstrap 5.3," getbootstrap.com. [Online]. Available:
https://getbootstrap.com/docs/5.3/layout/grid/. [Accessed: Oct. 2, 2026].

[5] Vite Team, "Vite — Next Generation Frontend Tooling," vite.dev. [Online]. Available:
https://vite.dev/. [Accessed: Oct. 2, 2026].

[6] W3C, "Markup Validation Service," validator.w3.org. [Online]. Available:
https://validator.w3.org/. [Accessed: Oct. 2, 2026].

## How the libraries are used

1. Bootstrap supplies the grid, navbar, buttons, forms and spacing utilities for every
   page. It is imported once in `src/main.jsx`. Its JavaScript handles the navbar
   collapsing to a hamburger on small screens, so none was written for that.
2. React supplies components, props, state and event handling. `useState` holds the cart
   in `App.jsx`.
3. Vite builds the project. `vite.config.js` sets `base: './'` so the built page refers to
   its files relatively, which is what lets it work when served from a Cloud Storage
   bucket rather than a domain root.
4. The project started from the Vite React template, created with
   `npm create vite@latest -- --template react`. Everything under `src/components/`, plus
   `src/App.jsx`, `src/index.css` and `src/App.css`, was written for this project.

## Product images

The 25 photographs come from Wikimedia Commons and were resized to 900 x 900. Each one's
author, licence and source page is recorded in `public/images/CREDITS.json`. Licences:
15 CC BY-SA 4.0, 6 CC0, 2 CC BY 2.0, and 2 CC BY-SA 3.0. The CC0 images need no credit;
the others are credited in that file.

### Citations

The full list of 25 entries is in `_image_citations.md`. Each one reads like this:

[1] Petar Milošević, "Mizuno Wave Ibuki 2," Wikimedia Commons. [Online]. Available:
https://commons.wikimedia.org/wiki/File%3AMizuno_Wave_Ibuki_2.jpg. [Accessed: Oct. 2,
2026]. Licensed under CC BY-SA 4.0.

## How the code works

The code is explained on the other wiki pages, each covering the part it demonstrates.

1. The **home** page explains the React side: how the cart is held in `App.jsx` with
   `useState`, why the count and subtotal are worked out from it rather than stored, how
   props pass data down, and how `.map()` builds the product grid and the cart lines.
2. The **mobile ready demo** page explains the Bootstrap side: the navbar class by class,
   the responsive grid columns, and the custom media queries.
3. The **createAccount demo** page explains the validation: what `validate()` returns, why
   the form carries `noValidate`, and how each error reaches its own field.

The JavaScript written for this project, rather than supplied by a library, is the cart
state in `App.jsx` with its add, increase, decrease and remove handlers, and the
validation logic in the two account views.


## AI USAGE
I used an AI coding assistant on this project. It runs in the command line, not as a chat window. What I did with AI:

1. Learning React

I typed the React components and with the help of AI for syntax and systematic review. For each one the assistant gave me a short reference on the syntax that component needed, like how a props list is written or how a form submit is handled. Then I try to write the file and had it checked before moving on. It usually is wrong but it will fix the issue and point it out for me

Some examples include: ProductCard, ProductDetailView, CreateAccountView


2. Learning syntax and implement new systems

ShopView for pagination, CartView for the cart page, the App.jsx wiring, the two CSS files, the products.json data, the 25 product photos, and the project setup in general to be organize.
Four more files were edit through the use of AI. ProductCard and ProductDetailView , CreateAccountView, and AccountView, CartItem and CartView.



3. Verifications

The assistant also acted as a checker. Every file was verified rather than assumed to be right, both while I was writing it and after each change. The components I typed were compared line by line and linted. Mistakes and typos were caught before I moved on, such as a file that had been saved under the wrong name.


4. Writing and organising the wiki

I used the agent to help organise the wiki by creating empty and we would walk through it one by one and make the files together. It also reduced my confusion if i misunderstood some system and would correct me if I was wrong. 


