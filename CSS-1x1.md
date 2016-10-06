# Class1 sei ein beliebig tief unter Class2

```css
.class2 .class1 {
  border-color: green;
}
```

```html
<div class="class2">
  <div>
    <div class="class1">
    </div>
  </div>
</div>
```

# Class1 sei ein direktes Kind von Class2

```css
.class2 > .class1 {
  border-color: green;
}
```

```html
<div class="class2">
  <div class="class1">
  </div>
</div>
```

# Jede Element dass Class1 sowie auch Class2 ist

```css
.class2.class1 {
  border-color: green;
}
```

```html
<div class="class2 class1">
</div>
```