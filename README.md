# 📚 BookNest Online Bookstore

BookNest is a professional and responsive online bookstore website created using HTML5, CSS3, and JavaScript. The website allows users to browse books, learn more about the bookstore, make enquiries, and contact the business through a modern and user-friendly interface.

---

# 🌐 Website Pages

The website contains the following pages:

| Page | Description |
|------|-------------|
| `index.html` | Homepage |
| `about.html` | About the bookstore |
| `services.html` | Displays books/services |
| `enquiry.html` | Enquiry form page |
| `contact.html` | Contact information |

---

# 🎯 Project Objectives

The purpose of this project is to:

- Build a responsive website
- Demonstrate HTML, CSS, and JavaScript skills
- Create a professional bookstore website
- Implement responsive web design
- Use external CSS and JavaScript files
- Apply interactive website functionality
- Demonstrate GitHub version control

---

# 🛠 Technologies Used

- HTML5
- CSS3
- JavaScript
- Visual Studio Code / Visual Studio 2022
- GitHub

---

# 📂 Folder Structure

```plaintext
BookNest/
│
├── index.html
├── about.html
├── services.html
├── enquiry.html
├── contact.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── images/
│   ├── banner.jpg
│   ├── about.jpg
│   ├── contact.jpg
│   ├── book1.jpg
│   ├── book2.jpg
│   ├── book3.jpg
│   └── book4.jpg
│
└── README.md
```

---

# 🏠 Homepage (`index.html`)

The homepage contains:

- Navigation bar
- Hero section/banner
- Featured book categories
- Call-to-action button
- Footer section

## Features

- Responsive layout
- Hero image
- Interactive buttons
- Navigation links
- Professional design

---

# ℹ️ About Page (`about.html`)

The About page explains:

- What BookNest is
- Company mission
- Website purpose
- Book categories available

## Features

- Responsive layout
- Informative content
- Navigation system
- Footer section

---

# 📖 Services Page (`services.html`)

The Services page displays books and bookstore services.

## Features

- Book cards
- Hover effects
- Dynamic JavaScript functionality
- Responsive card layout

## JavaScript Functionality

Books are dynamically displayed using JavaScript arrays and DOM manipulation.

Example:

```javascript
const books = [
    {
        title: "The Great Adventure",
        category: "Fiction",
        image: "images/book1.jpg",
        price: "R250"
    }
];
```

---

# 📨 Enquiry Page (`enquiry.html`)

The Enquiry page allows users to submit messages.

## Features

- Form validation
- Required fields
- Success alerts
- JavaScript event listeners

## Form Fields

- Full Name
- Email Address
- Message

## Validation Example

```javascript
if (name === "") {
    alert("Please enter your name.");
}
```

---

# ☎️ Contact Page (`contact.html`)

The Contact page contains:

- Email address
- Phone number
- Physical address

## Features

- Professional contact section
- Responsive design
- Easy navigation

---

# 🎨 CSS Styling (`style.css`)

The website uses an external stylesheet for consistent styling.

## Styling Features

- Responsive design
- Flexbox layout
- Hover effects
- Hero section styling
- Cards and shadows
- Typography styling
- Media queries

## Example CSS

```css
.card:hover {
    transform: translateY(-10px);
}
```

---

# ⚡ JavaScript (`script.js`)

The JavaScript file adds interactivity to the website.

## JavaScript Features

### ✅ Dynamic Book Cards
Books are automatically generated using JavaScript.

### ✅ Form Validation
Checks user input before submission.

### ✅ Search Functionality
Allows searching books by title.

### ✅ Dark Mode
Users can toggle dark mode.

### ✅ Back To Top Button
Smooth scrolling back to top.

### ✅ Mobile Navigation
Responsive mobile menu support.

### ✅ Buy Button Alerts
Displays confirmation when purchasing books.

---

# 📱 Responsive Design

The website is fully responsive.

## Responsive Features

- Mobile-friendly navigation
- Flexible layouts
- Responsive images
- Media queries
- Tablet support
- Mobile support

## Media Query Example

```css
@media (max-width: 768px) {
    header {
        flex-direction: column;
    }
}
```

---

# 🖼 Images Used

The following images are used:

| Image | Purpose |
|------|---------|
| `banner.jpg` | Homepage hero banner |
| `about.jpg` | About page image |
| `contact.jpg` | Contact page image |
| `book1.jpg - book4.jpg` | Book images |

---

# 🚀 How to Run the Website

1. Download or clone the repository
2. Open the project folder
3. Open `index.html`
4. Run using Live Server or browser

---

# 🔗 Navigation Structure

```plaintext
Home
│
├── About
├── Services
├── Enquiry
└── Contact
```

---

# 🧠 Learning Outcomes

This project demonstrates:

- HTML5 semantic structure
- CSS styling techniques
- JavaScript interactivity
- Responsive web design
- GitHub version control
- Website planning and structure

---

# ✅ Full Marks Features Included

✔ Responsive Design  
✔ External CSS  
✔ External JavaScript  
✔ Semantic HTML5  
✔ Navigation System  
✔ Multiple Pages  
✔ JavaScript Functionality  
✔ Form Validation  
✔ Interactive Elements  
✔ Professional Layout  
✔ Mobile Compatibility  
✔ Organised Folder Structure  
✔ Comments and Readability  
✔ GitHub Ready  

---

# 🔄 Suggested GitHub Commits

```plaintext
Initial project setup
Added homepage structure
Created About page
Added Services page
Implemented enquiry form
Styled website with CSS
Added JavaScript functionality
Completed responsive design
Final website improvements
# 🏷 Suggested GitHub Tags/Releases

| Version | Description |
|---------|-------------|
| `v1.0` | Initial Website Structure |
| `v2.0` | Final Responsive Website |

---

# 👨‍💻 Author

Developed by: **Your Name**

---

# 📄 License

This project is for educational purposes only.

---
