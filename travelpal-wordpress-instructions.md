# TravelPal WordPress Instructions

## HTML Code for TravelPal Box
```html
<div id="travelpal">
  <h2>TravelPal</h2>
  <p>Your guide to exploring Upstate NY Canals!</p>
</div>
```

## CSS Code
```css
#travelpal {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: white;
  color: #032B44;
  padding: 1em;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
  min-width: 220px;
  z-index: 1000;
}
#travelpal h2 {
  margin-top: 0;
  font-size: 1.2em;
}
```

## Steps to Add to WordPress Home Page
1. Go to your Home page in WordPress (**Pages > All Pages**, then edit your Home page).
2. Add a **Custom HTML block** and paste the HTML code above.
3. Go to **Appearance > Customize > Additional CSS** and paste the CSS code above.
4. Publish and check your site.

## Troubleshooting Tips
- Make sure you add both the HTML and CSS.
- Refresh the page after publishing.
- Use a widget or theme file if you want TravelPal on all pages.
- If the box doesn't show up:
  - Confirm the HTML is present in your page content.
  - Confirm the CSS is present in Appearance > Customize > Additional CSS.
  - Clear your site and browser cache.
  - Try adding !important to each CSS property if your theme overrides styles.

## Example: Combined Code Block for Reference
```html
<style>
#travelpal {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: white;
  color: #032B44;
  padding: 1em;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
  min-width: 220px;
  z-index: 1000;
}
#travelpal h2 {
  margin-top: 0;
  font-size: 1.2em;
}
</style>

<div id="travelpal">
  <h2>TravelPal</h2>
  <p>Your guide to exploring Upstate NY Canals!</p>
</div>
```