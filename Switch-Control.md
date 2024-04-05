# Analyse 🔍 
##  Wat is switch control?
Switch control kan gebruikt worden voor meerdere dingen zoals:
* Dark/Light mode
* Aan/uit knop
* Toestaan/Weigeren (zoals je in cookies meldingen ziet van een website)
* Instellingen opties

##  Core functionality
Switch control geeft gebruikers mogelijkheden om een interactie te gebruiken voor instellingen of opties.

# Schets 🎨 
### Interactie schets:

### Breakdown Schets:

# Bouwen 👩‍💻 
HTML
Voor de html heb ik niet veel nodig gelukkig. Alleen een ```checkbox``` en een ```label``` dat ik inprincipe een andere tag kan krijgen voor de Day en Night:
```html
<input id="checkbox_toggle" type="checkbox" class="check">
<div class="checkbox">
  <label class="slide" for="checkbox_toggle">
    <label class="toggle" for="checkbox_toggle"></label>
    <label class="text" for="checkbox_toggle">Day</label>
    <label class="text" for="checkbox_toggle">Night</label>
  </label>
</div>
```

# Testen 🧪 