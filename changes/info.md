# Change Log

## Latest update

- Updated profile section layout in `index.html`.
  - Wrapped the profile image and `John Doe` name in a `.profile-card` container.
  - Changed profile image and name styling so the name appears below the image.

## Code changes

### HTML

```html
<div class="profile-card">
  <img
    class="profile-img"
    src="/images/blank-profile-picture.jpeg"
    alt="profile"
  />
  <p class="profile-username">John Doe</p>
</div>
```

### CSS

```css
.profile-card {
  float: right;
  margin-right: 10px;
  text-align: center;
}
img.profile-img {
  max-width: 100px;
  height: 50px;
  border-radius: 50px;
  display: block;
  margin: 0 auto;
}
.profile-username {
  font-size: 1em;
  font-weight: bold;
  margin: 8px 0 0;
}
```
