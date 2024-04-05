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
![IMG_20240405_101049_hdr~2](https://github.com/Einanas/S9-progressive-enhancement/assets/144671961/fecfdde4-84ee-435e-8614-6fe22a75e203)

### Breakdown Schets:
![IMG_20240405_101049_hdr~3](https://github.com/Einanas/S9-progressive-enhancement/assets/144671961/6c38f3f6-ccca-497b-890f-e9cca838bbd8)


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

### Zero State
Als je nog niks hebt gedaan dan zie je dit:

![image](https://github.com/Einanas/S9-progressive-enhancement/assets/144671961/17b55633-77bb-4a87-afb8-d2f52c209867)

### Active State
Als je op de switch knopjes drukt dan zie je dit:

![image](https://github.com/Einanas/S9-progressive-enhancement/assets/144671961/2a4e6085-d0ed-446f-b1ec-eb0c9f466aa9)


# Testen 🧪 
```<input>```
![image](https://github.com/Einanas/S9-progressive-enhancement/assets/144671961/cff4420d-6c77-4116-a409-8fa7b790a858)
```<label>```
![image](https://github.com/Einanas/S9-progressive-enhancement/assets/144671961/be5c57fc-19c0-4265-ad7e-1a23470514cf)
