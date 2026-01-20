# JavaScript Basics - DOM Manipulation

This project demonstrates comprehensive JavaScript DOM (Document Object Model) manipulation techniques with interactive examples. It covers essential concepts for working with HTML elements, handling events, and creating dynamic web pages.

## 📁 Project Structure

```
javascript-basics/
│
├── index.html       # HTML structure with interactive elements
├── styles.css       # CSS styling for the page
├── script.js        # JavaScript DOM manipulation examples
└── README.md        # Project documentation
```

## 🎯 Purpose

This project serves as a learning resource for understanding:
- How JavaScript interacts with HTML elements
- Different ways to select and manipulate DOM elements
- Event handling and user interactions
- Dynamic content creation and modification
- Browser APIs (localStorage, sessionStorage)

---

## 📄 File Explanations

### **index.html**

The HTML file provides the structure for all DOM manipulation examples.

#### Key Sections:

1. **Element Selection Examples**
   - Contains paragraphs with IDs and classes for demonstrating different selection methods
   - Includes a `data-info` attribute for custom data attribute selection

2. **Event Handling Examples**
   - **Click Button**: Demonstrates single-click events
   - **Double Click Button**: Shows double-click event handling
   - **Text Input**: Captures keyboard input in real-time
   - **Hover Button**: Responds to mouse enter/leave events

3. **Content Manipulation Examples**
   - **Content Box**: A `<div>` element that demonstrates `textContent` and `innerHTML` changes
   - **Change Text/HTML Buttons**: Triggers content modifications

4. **Style Manipulation Examples**
   - **Style Box**: A styled `<div>` for demonstrating CSS property changes
   - **Buttons**: Change colors, sizes, and toggle CSS classes

5. **Element Creation & Removal**
   - **Item List**: A `<ul>` (unordered list) with initial items
   - **Add/Remove Buttons**: Dynamically add or remove list items

6. **Parent/Child Navigation**
   - **Parent Div**: Contains multiple child elements
   - **Count Button**: Demonstrates DOM traversal to count children

#### Important HTML Elements:

- `<!DOCTYPE html>`: Declares the document type as HTML5
- `<meta charset="UTF-8">`: Sets character encoding to UTF-8
- `<meta name="viewport">`: Makes the page responsive on mobile devices
- `<link rel="stylesheet">`: Links the external CSS file
- `<script src="script.js">`: Links the JavaScript file at the end for better performance

---

### **styles.css**

The CSS file provides clean, simple styling for the interactive elements.

#### Key Styles:

1. **Universal Reset** (`*`)
   - Removes default margins and paddings
   - Sets `box-sizing: border-box` for consistent sizing

2. **Body Styles**
   - Sets font family to Arial (sans-serif)
   - Adds padding and light gray background
   - Sets line-height for better readability

3. **Container**
   - Centers content with `max-width: 800px` and `margin: 0 auto`
   - White background with rounded corners (`border-radius`)
   - Subtle shadow for depth (`box-shadow`)

4. **Section Styling**
   - Each section has light gray background (`#f9f9f9`)
   - Padding and margin for spacing
   - Rounded corners for modern look

5. **Button Styles**
   - Blue background (`#007bff`)
   - White text with no border
   - Hover effect (darker blue on hover)
   - Rounded corners and cursor pointer

6. **Input Fields**
   - Consistent padding and border styling
   - Light border color (`#ddd`)
   - Fixed width (200px)

7. **Box Class**
   - Used for demonstration boxes
   - Gray background with border
   - Padding for content spacing

8. **Highlight Class**
   - Yellow background with orange border
   - Bold text
   - Used for toggling visual emphasis

9. **List Items**
   - Light gray background
   - Padding and margin for spacing
   - Rounded corners

---

### **script.js**

The JavaScript file contains comprehensive DOM manipulation examples organized into logical sections.

#### Main Sections:

1. **ELEMENT SELECTION**
   - `getElementById()`: Selects element by unique ID
   - `getElementsByClassName()`: Returns HTMLCollection of elements with a class
   - `getElementsByTagName()`: Returns all elements with specific tag name
   - `querySelector()`: Returns first match using CSS selector
   - `querySelectorAll()`: Returns all matches as NodeList
   - Data attribute selection: `querySelector('[data-info="custom"]')`

2. **READING & CHANGING CONTENT**
   - `textContent`: Gets/sets text only (no HTML rendering)
   - `innerHTML`: Gets/sets HTML content (can include tags)
   - `innerText`: Similar to textContent but respects CSS styling

3. **CHANGING STYLES**
   - Direct style property: `element.style.backgroundColor = 'blue'`
   - `cssText`: Set multiple styles at once
   - CSS property names use camelCase (e.g., `backgroundColor` not `background-color`)

4. **CLASS MANIPULATION**
   - `classList.add()`: Add a CSS class
   - `classList.remove()`: Remove a CSS class
   - `classList.toggle()`: Add if absent, remove if present
   - `classList.contains()`: Check if class exists
   - `classList.replace()`: Replace one class with another

5. **CREATING NEW ELEMENTS**
   - `createElement()`: Creates a new element
   - Set properties: `className`, `id`, `textContent`
   - `innerHTML`: Create complex HTML structures easily

6. **INSERTING ELEMENTS**
   - `appendChild()`: Add as last child
   - `insertBefore()`: Insert before a specific element
   - `insertAdjacentHTML()`: Insert HTML at specific positions
     - Positions: `'beforebegin'`, `'afterbegin'`, `'beforeend'`, `'afterend'`

7. **REMOVING ELEMENTS**
   - `remove()`: Remove element from DOM
   - `removeChild()`: Remove specific child element

8. **TRAVERSING THE DOM**
   - **Parent**: `parentElement`, `parentNode`
   - **Children**: `children`, `childNodes`, `firstElementChild`, `lastElementChild`
   - **Siblings**: `nextElementSibling`, `previousElementSibling`
   - `closest()`: Find nearest ancestor matching selector

9. **EVENT HANDLING**
   - `addEventListener()`: Attach event handlers
   - Event types: `'click'`, `'dblclick'`, `'mouseenter'`, `'mouseleave'`, `'input'`, `'keydown'`
   - Event object properties: `key`, `keyCode`, `ctrlKey`, `shiftKey`
   - `event.target`: The element that triggered the event

10. **EVENT DELEGATION**
    - Attach event to parent element
    - Handle events from child elements
    - More efficient than attaching to each child
    - Example: Click handler on list catches clicks on all list items

11. **BUTTON HANDLERS**
    - Demonstrates practical event handling
    - Modifies content, styles, and DOM structure
    - Uses closures to access variables from outer scope

12. **TIMING FUNCTIONS**
    - `setTimeout()`: Execute code once after delay
    - `setInterval()`: Execute code repeatedly at intervals
    - `clearInterval()`: Stop an interval timer

13. **WINDOW & DOCUMENT PROPERTIES**
    - `window.innerWidth/innerHeight`: Browser window dimensions
    - `document.title/URL/domain`: Document information
    - `window.scrollY/scrollX`: Current scroll position

14. **LOCAL STORAGE**
    - `localStorage.setItem()`: Store data persistently
    - `localStorage.getItem()`: Retrieve stored data
    - `localStorage.removeItem()`: Delete specific item
    - `localStorage.clear()`: Delete all stored data
    - Store objects: Must use `JSON.stringify()` and `JSON.parse()`

15. **SESSION STORAGE**
    - Similar to localStorage but cleared when tab closes
    - `sessionStorage.setItem()`: Store session data

16. **USEFUL DOM MANIPULATION PATTERNS**
    - `toggleVisibility()`: Show/hide elements
    - `scrollToElement()`: Smooth scroll to element
    - `isInViewport()`: Check if element is visible in viewport
    - `getFormData()`: Extract all form values as object

---

## 🚀 How to Use

1. **Open the Project**
   - Open `index.html` in a web browser
   - Open browser DevTools (F12 or right-click → Inspect)

2. **View Console Output**
   - Check the Console tab for logs from script.js
   - See element selections, style changes, and event logs

3. **Interact with Examples**
   - Click buttons to see DOM manipulation in action
   - Type in input fields to see event handling
   - Observe how JavaScript modifies HTML and CSS dynamically

4. **Explore the Code**
   - Open `script.js` in a code editor
   - Read comments to understand each concept
   - Modify code and refresh browser to experiment

---

## 🔑 Key Concepts Demonstrated

### **DOM (Document Object Model)**
- Tree-like representation of HTML document
- JavaScript can access and modify any element
- Changes are reflected immediately in the browser

### **Event-Driven Programming**
- Code responds to user actions (clicks, typing, etc.)
- Events bubble up from child to parent elements
- Event delegation improves performance

### **Dynamic Web Pages**
- Content can change without page reload
- JavaScript creates truly interactive experiences
- Foundation for modern web applications

### **Browser APIs**
- localStorage/sessionStorage for data persistence
- Window and document objects for page information
- Timing functions for delayed or repeated actions

---

## 📚 Glossary of Terms

### **Abbreviations**

- **API** - Application Programming Interface
- **CSS** - Cascading Style Sheets
- **DOM** - Document Object Model
- **HTML** - HyperText Markup Language
- **ID** - Identifier
- **JSON** - JavaScript Object Notation
- **RGB** - Red Green Blue
- **RGBA** - Red Green Blue Alpha (with transparency)
- **URL** - Uniform Resource Locator
- **UTF** - Unicode Transformation Format
- **W3C** - World Wide Web Consortium

### **Key Terms**

- **Attribute**: Additional information about HTML elements (e.g., `id`, `class`, `data-*`)
- **Camel Case**: Naming convention where words are joined and each word (except first) starts with capital letter (e.g., `backgroundColor`)
- **Class**: Reusable identifier that can be applied to multiple elements
- **Element**: Individual HTML component (e.g., `<div>`, `<button>`, `<p>`)
- **Event**: Action that occurs in the browser (e.g., click, scroll, keypress)
- **Event Handler**: Function that responds to an event
- **Event Listener**: Method that waits for specific events to occur
- **HTMLCollection**: Live collection of HTML elements (updates automatically)
- **ID**: Unique identifier for a single element on a page
- **Method**: Function that belongs to an object
- **Node**: Any element in the DOM tree (elements, text, comments)
- **NodeList**: Static or live collection of nodes
- **Property**: Characteristic of an object (e.g., `textContent`, `className`)
- **Selector**: Pattern used to select elements (e.g., `#myId`, `.myClass`, `div`)
- **Tag**: HTML element name enclosed in angle brackets (e.g., `<div>`, `<p>`)
- **Traverse**: Navigate through the DOM tree structure

### **DOM-Specific Terms**

- **appendChild**: Adds a node as the last child of a parent element
- **classList**: Property that provides methods to manipulate CSS classes
- **closest**: Finds the nearest ancestor element matching a selector
- **createElement**: Creates a new HTML element
- **getElementById**: Selects element with specific ID
- **innerHTML**: Property for getting/setting HTML content as a string
- **insertBefore**: Inserts a node before a specified child node
- **parentElement**: Returns the parent element of a node
- **querySelector**: Selects first element matching a CSS selector
- **querySelectorAll**: Selects all elements matching a CSS selector
- **remove**: Removes an element from the DOM
- **textContent**: Property for getting/setting text content (no HTML)

### **Storage Terms**

- **localStorage**: Browser storage that persists until manually cleared
- **sessionStorage**: Browser storage that clears when tab/browser closes
- **JSON.stringify**: Converts JavaScript object to JSON string
- **JSON.parse**: Converts JSON string back to JavaScript object

---

## 💡 Learning Tips

1. **Start with Selection**: Master different ways to select elements before manipulation
2. **Use Console**: Always check `console.log()` output to understand what's happening
3. **Experiment**: Modify the code and see what changes in the browser
4. **Read Comments**: Every section has explanations and examples
5. **One Concept at a Time**: Focus on understanding one section before moving to next
6. **Practice**: Create your own HTML elements and try manipulating them

---

## 🔗 Additional Resources

- [MDN Web Docs - DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [MDN - Introduction to the DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
- [JavaScript.info - Document](https://javascript.info/document)
- [W3Schools - JavaScript HTML DOM](https://www.w3schools.com/js/js_htmldom.asp)

---

## 📝 License

This project is created for educational purposes. Feel free to use, modify, and distribute for learning.

---

## 👤 Author

Created as a comprehensive JavaScript DOM manipulation tutorial for beginners and intermediate learners.

---

**Happy Learning! 🎉**
