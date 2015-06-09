## Sidebar en Button

In Etherpad is een custom sidebar toegevoegd met daarin de "Analyseer Tekst" button. Dit is gedaan met behulp van de plugin ep_add_buttons (in de node_modules map). In de plugin is in het bestand ep_add_buttons/static/js/add_buttons.js de code aangepast. De button word daar geïnitialiseerd, de sidebar en button worden toegevoegd aan het editor screen, en een functie is gekoppeld aan een button click.
 
Als de button word geklikt word een functie aangeroepen, deze maakt een AJAX call naar de url: example_link.com/p/PAD_ID/exports/txt. Deze link geeft de huidige tekst in de pad terug. Dit is in plain text formaat, maar door 'txt' in de link te veranderen naar 'html' of 'etherpad' kan dit ook als html of etherpad formaat worden gereturned.

De styling voor de sidebar en de button zijn opgeslagen in een map bedoeld voor custom css:
etherpad-lite/node_modules/ep_etherpad-lite/static/custom/pad.css. 
Voor meer informatie hierover zie: [http://etherpad.org/doc/v1.4.0/#index_custom_static_files](http://etherpad.org/doc/v1.4.0/#index_custom_static_files)