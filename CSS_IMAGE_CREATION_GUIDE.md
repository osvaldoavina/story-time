# CSS & JavaScript Image Creation Guide for Storybooks

## Table of Contents
1. [Introduction](#introduction)
2. [CSS Techniques](#css-techniques)
3. [JavaScript Dynamic Elements](#javascript-dynamic-elements)
4. [Complete Example](#complete-example)
5. [Best Practices](#best-practices)
6. [Common Patterns](#common-patterns)

---

## Introduction

This guide demonstrates how to create visual scenes and illustrations using pure CSS and JavaScript, without relying on external image files. This approach offers:

- **Performance**: No image loading required
- **Scalability**: Vector-based, scales perfectly
- **Customization**: Easy to modify colors, sizes, animations
- **Interactivity**: Can respond to user actions
- **File size**: Minimal impact on bundle size

---

## CSS Techniques

### 1. Basic Shape Creation

#### Using Pseudo-elements (::before and ::after)

Each element can have two pseudo-elements that act as additional "virtual" elements:

```css
.illustration {
    position: relative;
    width: 100%;
    height: 300px;
    background: linear-gradient(to bottom, #87CEEB 0%, #E0F6FF 100%);
}

/* First element */
.illustration::before {
    content: '';
    position: absolute;
    top: 50px;
    left: 100px;
    width: 100px;
    height: 100px;
    background: #FFD700;
    border-radius: 50%; /* Makes it a circle */
}

/* Second element */
.illustration::after {
    content: '';
    position: absolute;
    bottom: 20px;
    right: 50px;
    width: 150px;
    height: 80px;
    background: #8B4513;
    border-radius: 10px; /* Rounded rectangle */
}
```

### 2. Creating Complex Shapes

#### Triangles (using borders)

```css
.triangle {
    width: 0;
    height: 0;
    border-left: 50px solid transparent;
    border-right: 50px solid transparent;
    border-bottom: 100px solid #4A0080; /* Triangle pointing up */
}

/* Triangle pointing down */
.triangle-down {
    border-top: 100px solid #4A0080;
    border-bottom: none;
}

/* Triangle pointing right */
.triangle-right {
    border-top: 50px solid transparent;
    border-bottom: 50px solid transparent;
    border-left: 100px solid #4A0080;
}
```

#### Custom Shapes (using clip-path)

```css
/* Tree shape */
.tree {
    width: 60px;
    height: 100px;
    background: linear-gradient(to bottom,
        #8B4513 0%,
        #654321 40%,
        #228B22 40%,
        #2E8B57 100%);
    clip-path: polygon(
        50% 0%,      /* Top point */
        0% 40%,      /* Left shoulder */
        30% 40%,     /* Left trunk top */
        30% 100%,    /* Left trunk bottom */
        70% 100%,    /* Right trunk bottom */
        70% 40%,     /* Right trunk top */
        100% 40%     /* Right shoulder */
    );
}
```

### 3. Gradient Backgrounds

#### Linear Gradients

```css
/* Simple two-color gradient */
.sky {
    background: linear-gradient(to bottom, #87CEEB 0%, #E0F6FF 100%);
}

/* Multi-color gradient */
.rainbow {
    background: linear-gradient(135deg,
        #FF6B9D 0%,
        #FEC194 25%,
        #EED971 50%,
        #C5E99B 75%,
        #9ED9D8 100%);
}

/* Split background (floor and sky) */
.room {
    background: linear-gradient(to bottom,
        #87CEEB 0%,      /* Sky start */
        #E0F6FF 50%,     /* Sky end */
        #8B7355 50%,     /* Floor start (hard stop) */
        #A0826D 100%     /* Floor end */
    );
}
```

#### Radial Gradients

```css
/* Circular gradient from center */
.portal {
    background: radial-gradient(circle at center,
        #00D9FF 0%,
        #0080FF 30%,
        #0040C0 60%,
        #001A4D 100%);
}

/* Energy glow effect */
.energy {
    background: radial-gradient(circle,
        rgba(255, 215, 0, 0.8) 0%,
        rgba(255, 165, 0, 0.4) 50%,
        transparent 70%);
}
```

### 4. Border Techniques

```css
/* Simple border */
.window {
    border: 8px solid #654321;
}

/* Multiple borders using box-shadow */
.fancy-border {
    border: 8px solid #FFD700;
    box-shadow:
        0 0 30px rgba(255, 215, 0, 0.8),      /* Outer glow */
        inset 0 0 20px rgba(0, 0, 0, 0.2);    /* Inner shadow */
}

/* Dashed border for gears */
.gear {
    border: 6px dashed #8B4500;
    border-radius: 50%;
}
```

### 5. Shadows and Depth

```css
/* Drop shadow */
.elevated {
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

/* Inset shadow (depth) */
.recessed {
    box-shadow: inset -5px -5px 10px rgba(0, 0, 0, 0.3);
}

/* Multiple shadows */
.complex {
    box-shadow:
        0 5px 15px rgba(0, 0, 0, 0.3),        /* Main shadow */
        inset 0 0 20px rgba(255, 255, 255, 0.5); /* Inner highlight */
}

/* Filter drop-shadow (for non-rectangular shapes) */
.wizard {
    filter: drop-shadow(0 0 20px #9D4EDD);
}
```

### 6. Animations

#### Keyframe Animations

```css
/* Floating animation */
@keyframes float {
    0%, 100% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-30px);
    }
}

.floating-rock {
    animation: float 4s ease-in-out infinite;
}

/* Spinning animation */
@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.portal-ring {
    animation: spin 4s linear infinite;
}

/* Pulse animation */
@keyframes pulse {
    0%, 100% {
        transform: scale(1);
        opacity: 1;
    }
    50% {
        transform: scale(1.2);
        opacity: 0.6;
    }
}

.energy-ball {
    animation: pulse 1.5s ease-in-out infinite;
}

/* Color shift animation */
@keyframes colorShift {
    0% { filter: hue-rotate(0deg); }
    100% { filter: hue-rotate(360deg); }
}

.time-world {
    animation: colorShift 8s ease-in-out infinite;
}
```

#### Animation Properties

```css
.animated-element {
    animation-name: float;
    animation-duration: 3s;
    animation-timing-function: ease-in-out;
    animation-delay: 0.5s;
    animation-iteration-count: infinite;
    animation-direction: alternate; /* or normal, reverse, alternate-reverse */
    animation-fill-mode: forwards; /* or backwards, both, none */
}

/* Shorthand */
.animated-element {
    animation: float 3s ease-in-out 0.5s infinite alternate forwards;
}
```

### 7. Transform Techniques

```css
/* Position */
.positioned {
    transform: translate(50px, 100px); /* Move right 50px, down 100px */
    transform: translateX(50px);       /* Move right only */
    transform: translateY(100px);      /* Move down only */
}

/* Scale */
.scaled {
    transform: scale(1.5);             /* 150% size */
    transform: scale(0.5, 1.5);        /* 50% width, 150% height */
}

/* Rotate */
.rotated {
    transform: rotate(45deg);          /* Rotate 45 degrees */
    transform: rotate(180deg);         /* Upside down */
}

/* Transform origin (pivot point) */
.clock-hand {
    transform-origin: bottom center;   /* Rotate from bottom */
    transform: rotate(90deg);
}

/* Multiple transforms */
.complex-transform {
    transform: translate(-50%, -50%) scale(1.2) rotate(45deg);
}
```

---

## JavaScript Dynamic Elements

### 1. Creating Elements Dynamically

```javascript
// Get the container
const illustration = document.querySelector('.page-illustration');

// Create a new element
const sparkle = document.createElement('div');
sparkle.className = 'sparkle';

// Add styles programmatically
sparkle.style.position = 'absolute';
sparkle.style.top = '60px';
sparkle.style.right = '80px';
sparkle.style.width = '20px';
sparkle.style.height = '20px';
sparkle.style.background = 'radial-gradient(circle, #FFD700 0%, transparent 70%)';
sparkle.style.borderRadius = '50%';

// Append to container
illustration.appendChild(sparkle);
```

### 2. Creating Multiple Elements

```javascript
// Create multiple sparkles with a loop
for (let i = 1; i <= 3; i++) {
    const sparkle = document.createElement('div');
    sparkle.className = `sparkle${i}`;
    illustration.appendChild(sparkle);
}

// Create elements with different positions
const positions = [
    { top: '60px', right: '80px', delay: '0s' },
    { top: '100px', right: '120px', delay: '0.5s' },
    { top: '140px', right: '90px', delay: '1s' }
];

positions.forEach((pos, index) => {
    const sparkle = document.createElement('div');
    sparkle.className = `sparkle${index + 1}`;
    sparkle.style.top = pos.top;
    sparkle.style.right = pos.right;
    sparkle.style.animationDelay = pos.delay;
    illustration.appendChild(sparkle);
});
```

### 3. Conditional Element Creation

```javascript
// Add elements based on page index
function addIllustrationElements(illustration, pageIndex) {
    if (pageIndex === 0) {
        // Bedroom scene - add kid
        const kid = document.createElement('div');
        kid.className = 'kid';
        illustration.appendChild(kid);

    } else if (pageIndex === 1) {
        // Wizard scene - add sparkles
        for (let i = 1; i <= 3; i++) {
            const sparkle = document.createElement('div');
            sparkle.className = `sparkle${i}`;
            illustration.appendChild(sparkle);
        }

    } else if (pageIndex === 5) {
        // Portal scene - add particles
        for (let i = 1; i <= 3; i++) {
            const particle = document.createElement('div');
            particle.className = `particle${i}`;
            illustration.appendChild(particle);
        }
    }
}
```

### 4. Random Positioning

```javascript
// Create randomly positioned stars
function createStars(container, count) {
    for (let i = 0; i < count; i++) {
        const star = document.createElement('div');
        star.className = 'star';

        // Random position
        star.style.left = Math.random() * 100 + '%';
        star.style.top = Math.random() * 100 + '%';

        // Random size
        const size = Math.random() * 3 + 2; // 2-5px
        star.style.width = size + 'px';
        star.style.height = size + 'px';

        // Random animation delay
        star.style.animationDelay = Math.random() * 3 + 's';

        container.appendChild(star);
    }
}
```

---

## Complete Example

### HTML Structure

```html
<div class="page-illustration illustration-1" id="illustration-1"></div>
```

### CSS Styling

```css
/* Page 1 - Bedroom Scene */
.illustration-1 {
    background: linear-gradient(to bottom,
        #87CEEB 0%,     /* Sky blue */
        #E0F6FF 50%,    /* Light blue */
        #8B7355 50%,    /* Floor brown */
        #A0826D 100%    /* Light brown */
    );
    position: relative;
    overflow: hidden;
    width: 100%;
    height: 300px;
}

/* Window (using ::before) */
.illustration-1::before {
    content: '';
    position: absolute;
    top: 30px;
    right: 50px;
    width: 100px;
    height: 120px;
    background: linear-gradient(135deg, #B0E0E6 0%, #87CEEB 100%);
    border: 8px solid #654321;
    box-shadow:
        inset 0 0 30px rgba(255, 255, 255, 0.5),
        0 5px 20px rgba(0, 0, 0, 0.3);
}

/* Bed (using ::after) */
.illustration-1::after {
    content: '';
    position: absolute;
    bottom: 60px;
    left: 50%;
    transform: translateX(-50%);
    width: 200px;
    height: 80px;
    background: linear-gradient(to bottom,
        #8B4513 0%,     /* Dark wood */
        #654321 20%,    /* Darker wood */
        #DEB887 20%,    /* Bedding */
        #D2B48C 100%    /* Light bedding */
    );
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

/* Kid on bed (dynamically created) */
.illustration-1 .kid {
    position: absolute;
    bottom: 135px;
    left: 50%;
    transform: translateX(-50%);
    width: 50px;
    height: 50px;
    background: #FFD8A8; /* Skin color */
    border-radius: 50%;
    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3);
}

/* Kid's body */
.illustration-1 .kid::before {
    content: '';
    position: absolute;
    bottom: -35px;
    left: 50%;
    transform: translateX(-50%);
    width: 60px;
    height: 40px;
    background: #4A90E2; /* Blue shirt */
    border-radius: 10px 10px 5px 5px;
}

/* Kid's bored expression */
.illustration-1 .kid::after {
    content: '- -';
    position: absolute;
    top: 18px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 14px;
    font-weight: bold;
    color: #333;
    letter-spacing: 8px;
}
```

### JavaScript Implementation

```javascript
// Render function
function renderPages() {
    const container = document.getElementById('storyPages');

    storyPages.forEach((page, index) => {
        const pageDiv = document.createElement('div');
        pageDiv.className = 'story-page';
        pageDiv.id = `page-${index}`;

        let content = `
            <div class="page-illustration illustration-${index + 1}"
                 id="illustration-${index + 1}"></div>
            <div class="chapter-header">
                <div class="chapter-number">${page.chapter}</div>
                <div class="chapter-title-wrapper">
                    <div class="chapter-label">Chapter ${page.chapter}</div>
                    <h2 class="chapter-title">${page.title}</h2>
                </div>
            </div>
            <p>${page.content}</p>
        `;

        pageDiv.innerHTML = content;
        container.appendChild(pageDiv);

        // Add dynamic elements
        const illustration = pageDiv.querySelector('.page-illustration');
        addDynamicElements(illustration, index);
    });
}

// Add dynamic elements based on page
function addDynamicElements(illustration, pageIndex) {
    switch(pageIndex) {
        case 0: // Bedroom
            const kid = document.createElement('div');
            kid.className = 'kid';
            illustration.appendChild(kid);
            break;

        case 1: // Wizard
            for (let i = 1; i <= 3; i++) {
                const sparkle = document.createElement('div');
                sparkle.className = `sparkle${i}`;
                illustration.appendChild(sparkle);
            }
            break;

        case 5: // Portal
            for (let i = 1; i <= 3; i++) {
                const particle = document.createElement('div');
                particle.className = `particle${i}`;
                illustration.appendChild(particle);
            }
            break;
    }
}
```

---

## Best Practices

### 1. Layer Management

Use z-index to control overlapping:

```css
.background {
    z-index: 1;
}

.middle-layer {
    z-index: 5;
}

.foreground {
    z-index: 10;
}
```

### 2. Performance Optimization

```css
/* Use transform instead of top/left for animations */
/* BAD */
@keyframes move-bad {
    from { left: 0; }
    to { left: 100px; }
}

/* GOOD */
@keyframes move-good {
    from { transform: translateX(0); }
    to { transform: translateX(100px); }
}

/* Use will-change for frequently animated properties */
.animated {
    will-change: transform, opacity;
}
```

### 3. Responsive Design

```css
/* Use relative units */
.illustration {
    width: 100%;
    height: 300px;
}

.illustration .element {
    width: 20%; /* Instead of fixed 100px */
    height: 30%;
}

/* Media queries for mobile */
@media (max-width: 768px) {
    .illustration {
        height: 200px;
    }

    .illustration .element {
        font-size: 0.8em;
    }
}
```

### 4. Browser Compatibility

```css
/* Vendor prefixes for older browsers */
.element {
    -webkit-transform: rotate(45deg);
    -moz-transform: rotate(45deg);
    -ms-transform: rotate(45deg);
    transform: rotate(45deg);
}

/* Fallback backgrounds */
.gradient {
    background: #667eea; /* Fallback */
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

---

## Common Patterns

### 1. Character Creation

```css
/* Simple character */
.character {
    position: absolute;
}

/* Head */
.character::before {
    content: '';
    position: absolute;
    width: 50px;
    height: 50px;
    background: #FFD8A8;
    border-radius: 50%;
}

/* Body */
.character::after {
    content: '';
    position: absolute;
    top: 45px;
    left: -5px;
    width: 60px;
    height: 70px;
    background: #4A90E2;
    border-radius: 10px;
}
```

### 2. Natural Elements

```css
/* Sun */
.sun {
    width: 80px;
    height: 80px;
    background: radial-gradient(circle, #FFF9A0 0%, #FFD700 100%);
    border-radius: 50%;
    box-shadow: 0 0 40px rgba(255, 215, 0, 0.8);
}

/* Cloud */
.cloud {
    width: 100px;
    height: 40px;
    background: white;
    border-radius: 50px;
    position: relative;
}

.cloud::before {
    content: '';
    position: absolute;
    width: 50px;
    height: 50px;
    background: white;
    border-radius: 50%;
    top: -25px;
    left: 10px;
}

/* Water ripple */
.ripple {
    width: 100px;
    height: 100px;
    border: 3px solid rgba(0, 150, 255, 0.5);
    border-radius: 50%;
    animation: rippleExpand 2s ease-out infinite;
}

@keyframes rippleExpand {
    from {
        transform: scale(0);
        opacity: 1;
    }
    to {
        transform: scale(2);
        opacity: 0;
    }
}
```

### 3. Magical Effects

```css
/* Glow effect */
.glow {
    box-shadow:
        0 0 20px rgba(255, 215, 0, 0.8),
        0 0 40px rgba(255, 215, 0, 0.6),
        0 0 60px rgba(255, 215, 0, 0.4);
}

/* Shimmer animation */
@keyframes shimmer {
    0% { background-position: -200px 0; }
    100% { background-position: 200px 0; }
}

.shimmer {
    background: linear-gradient(90deg,
        transparent 0%,
        rgba(255, 255, 255, 0.8) 50%,
        transparent 100%);
    background-size: 200px 100%;
    animation: shimmer 2s infinite;
}

/* Energy particles */
.particle {
    width: 8px;
    height: 8px;
    background: #00D9FF;
    border-radius: 50%;
    box-shadow: 0 0 10px #00D9FF;
    animation: particleFloat 3s ease-in-out infinite;
}

@keyframes particleFloat {
    0%, 100% {
        transform: translateY(0) scale(1);
        opacity: 1;
    }
    50% {
        transform: translateY(-30px) scale(1.5);
        opacity: 0.5;
    }
}
```

---

## Tips for Developers

### 1. Planning Your Scene
- Sketch the scene on paper first
- Identify layers (background, middle ground, foreground)
- List all elements and their positions
- Determine which elements need animation

### 2. Development Workflow
1. Create the container with background
2. Add static elements using ::before and ::after
3. Add dynamic elements with JavaScript
4. Apply animations last
5. Test on different screen sizes

### 3. Debugging
```css
/* Add borders to see element boundaries */
.debug * {
    outline: 1px solid red;
}

/* Log positions in JavaScript */
console.log('Element position:', element.getBoundingClientRect());
```

### 4. Resources
- [CSS Tricks - Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [MDN Web Docs - CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations)
- [Can I Use - Browser compatibility](https://caniuse.com/)
- [Easing Functions - Animation timing](https://easings.net/)

---

## Conclusion

Creating illustrations with CSS and JavaScript provides:
- ✅ Fast loading times
- ✅ Perfect scalability
- ✅ Easy customization
- ✅ Interactive possibilities
- ✅ Small file sizes

Start simple and build complexity gradually. Combine basic shapes to create complex scenes!

Happy coding! 🎨✨

---

## Framework-specific Quick Guides and Examples

Below are short how-tos for the recommended libraries and links to CDN-based demo files (in `examples/`). These demos are minimal proofs-of-concept you can open in a browser.

### SVG.js + GSAP (Recommended)

- Demo: `examples/svg-gsap.html`
- When to use: scalable vector illustrations with smooth timeline animations.
- Quick steps:
    1. Add SVG.js + GSAP via CDN.
    2. Create an SVG drawing container and draw shapes with SVG.js.
    3. Use GSAP to animate DOM/SVG nodes (translate, rotate, scale, etc.).

### Fabric.js

- Demo: `examples/fabric-demo.html`
- When to use: interactive canvas objects (drag/drop, editing).
- Quick steps:
    1. Include Fabric.js via CDN.
    2. Create a Canvas and add shapes (Circle, Rect, Group).
    3. Use Fabric events (`object:moving`, `mouse:down`) to add interactivity.

### Rough.js

- Demo: `examples/rough-demo.html`
- When to use: hand-drawn style for whimsical children’s illustrations.
- Quick steps:
    1. Load Rough.js (ESM or bundled) and get a rough canvas.
    2. Draw shapes (rectangle, circle) with `rc.rectangle`/`rc.circle`.
    3. Combine hachure/fill styles for a sketchy look.

### Three.js

- Demo: `examples/threejs-demo.html`
- When to use: immersive 3D scenes or subtle 3D enhancements.
- Quick steps:
    1. Include Three.js (CDN).
    2. Create scene, camera, renderer and add light.
    3. Create meshes (Sphere, Box), animate with `requestAnimationFrame`.

### Lottie

- Demo: `examples/lottie-demo.html`
- When to use: designer-made vector animations exported from After Effects.
- Quick steps:
    1. Add `lottie-web` via CDN.
    2. Host or add a Lottie JSON path and call `lottie.loadAnimation`.
    3. Control playback (play, stop, goToAndStop) through Lottie's API.

---

If you'd like, I can now:
- Convert one of these CDN demos into an npm-based project with `package.json` and local build scripts; or
- Wire one demo into your `storybook.html` so each page uses the framework's artwork instead of CSS illustrations.

Which would you prefer next? (npm project / integrate into storybook / create more demos)
