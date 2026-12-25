# Cali16-

Mini-boutique statique CALI 16, conçue pour être affichée dans un navigateur ou
dans une Telegram Mini App.

## Prévisualisation locale

Depuis la racine du dépôt, lancez `python3 -m http.server 8000`, puis ouvrez
`http://localhost:8000`. Les polices, le style Tailwind et l'intégration
Telegram utilisent des ressources externes et nécessitent une connexion
Internet.

## Configuration

Les produits, formats, prix, horaires, zone de livraison, support Telegram et
FAQ sont regroupés dans l'objet `CONFIG` de `index.html`. Le panier est gardé
en mémoire dans le navigateur. Dans Telegram, la commande est transmise au bot
via `WebApp.sendData`; hors de Telegram, le bouton de commande ouvre le support
avec un récapitulatif.

L'image d'arrière-plan est `assets/cali16-background.jpg`.

Avant publication, vérifiez les règles applicables à la vente de CBD, les
mentions et informations produit requises ainsi que les modalités de commande
et de livraison.
