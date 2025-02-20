# **Bootstrap Buttons**

Buttons in Bootstrap are versatile UI components used to trigger actions or events. With a variety of styles, sizes, and states, Bootstrap buttons are easy to customize and responsive by default.

---

## **1. Basic Button Usage**

Bootstrap buttons are styled with the `.btn` class, combined with one of the predefined color classes:

| Class           | Description                          |
|------------------|--------------------------------------|
| `.btn-primary`   | Blue button (primary action)         |
| `.btn-secondary` | Gray button (secondary action)       |
| `.btn-success`   | Green button (indicates success)     |
| `.btn-danger`    | Red button (indicates danger)        |
| `.btn-warning`   | Yellow button (indicates caution)    |
| `.btn-info`      | Teal button (informational)          |
| `.btn-light`     | Light gray button (background use)   |
| `.btn-dark`      | Black button (for emphasis)          |
| `.btn-link`      | Button styled as a hyperlink         |

### **Example: Basic Buttons**

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-light">Light</button>
<button class="btn btn-dark">Dark</button>
<button class="btn btn-link">Link</button>
```

---

## **2. Button Sizes**

Bootstrap provides options for **small** and **large** buttons:

| Class          | Description               |
|-----------------|---------------------------|
| `.btn-lg`       | Large button              |
| `.btn-sm`       | Small button              |
| Default (none)  | Medium (default) button   |

### **Example: Button Sizes**

```html
<button class="btn btn-primary btn-lg">Large Button</button>
<button class="btn btn-secondary">Default Button</button>
<button class="btn btn-success btn-sm">Small Button</button>
```

---

## **3. Outline Buttons**

Outline buttons use a transparent background with colored borders. Add the `btn-outline-*` class to create them.

### **Example: Outline Buttons**

```html
<button class="btn btn-outline-primary">Primary</button>
<button class="btn btn-outline-secondary">Secondary</button>
<button class="btn btn-outline-success">Success</button>
<button class="btn btn-outline-danger">Danger</button>
<button class="btn btn-outline-warning">Warning</button>
<button class="btn btn-outline-info">Info</button>
<button class="btn btn-outline-light">Light</button>
<button class="btn btn-outline-dark">Dark</button>
```

---

## **4. Button States**

Bootstrap buttons can be styled to reflect different states, such as **active**, **disabled**, or **loading**.

### **Active State**
- Add the `.active` class to visually indicate an active state.

```html
<button class="btn btn-primary active">Active Button</button>
```

### **Disabled State**
- Use the `disabled` attribute to disable a button.
- Alternatively, use the `.disabled` class with `pointer-events: none` for non-button elements.

```html
<button class="btn btn-secondary" disabled>Disabled Button</button>
<a href="#" class="btn btn-light disabled" tabindex="-1" role="button" aria-disabled="true">Disabled Link</a>
```

---

## **5. Block-Level Buttons**

To make a button span the full width of its parent container, use the `.btn-block` class.

### **Example: Block Buttons**

```html
<button class="btn btn-success btn-block">Block Button</button>
```

> **Note:** In Bootstrap 5, use `d-block w-100` instead of `.btn-block`.

---

## **6. Button Groups**

Bootstrap allows buttons to be grouped together using `.btn-group` or `.btn-toolbar` classes.

### **Example: Button Group**

```html
<div class="btn-group" role="group" aria-label="Button Group">
  <button class="btn btn-primary">Left</button>
  <button class="btn btn-secondary">Middle</button>
  <button class="btn btn-danger">Right</button>
</div>
```

### **Toolbar Example**

```html
<div class="btn-toolbar" role="toolbar">
  <div class="btn-group me-2" role="group">
    <button class="btn btn-info">1</button>
    <button class="btn btn-info">2</button>
  </div>
  <div class="btn-group" role="group">
    <button class="btn btn-warning">3</button>
    <button class="btn btn-warning">4</button>
  </div>
</div>
```

---

## **7. Toggle Buttons**

Buttons can also be used as toggles with the `data-bs-toggle` attribute.

### **Example: Button Toggle**

```html
<button type="button" class="btn btn-primary" data-bs-toggle="button" aria-pressed="false">
  Toggle Button
</button>
```

---

## **8. Buttons with Icons**

Icons can be added to buttons using Bootstrap’s icon classes or third-party libraries like Font Awesome.

### **Example: Buttons with Icons**

```html
<button class="btn btn-primary">
  <i class="bi bi-cloud-upload"></i> Upload
</button>
<button class="btn btn-danger">
  <i class="bi bi-trash"></i> Delete
</button>
```

---

## **9. Button Animations**

For interactive designs, you can animate buttons using Bootstrap utilities or custom JavaScript.

### **Example: Loading Spinner Button**

```html
<button class="btn btn-primary" type="button" disabled>
  <span class="spinner-border spinner-border-sm" role="status" aria-hidden="true"></span>
  Loading...
</button>
```

---

## **10. Customization and Theming**

Buttons can be customized further using Bootstrap’s utilities and variables.

### **Custom Button Example**

```html
<button class="btn btn-primary rounded-pill">Rounded Button</button>
<button class="btn btn-secondary text-uppercase">Custom Button</button>
```

---

## **Common Use Cases**

### **Example: Form Submission Button**

```html
<form>
  <div class="form-group">
    <input type="text" class="form-control" placeholder="Enter Name">
  </div>
  <button type="submit" class="btn btn-success">Submit</button>
</form>
```

### **Example: Call-to-Action Button**

```html
<a href="https://example.com" class="btn btn-danger btn-lg">Get Started Now</a>
```
