# Boutique Diayma – Projet de correction de bugs

Projet : **Diayma**  
Version du SDK utilisée : **.NET Core 2.1**

## Bugs identifiés dans l’application

Lors de l’exploration de l’application, les bugs suivants ont été constatés :

1. **Traduction en espagnol non fonctionnelle**  
   Le changement de langue vers l’espagnol n’a aucun effet sur l’interface.

2. **Le stock des produits n’est pas mis à jour après une commande**  
   Lorsque une commande est validée, la quantité disponible du produit n’est pas décrémentée.

3. **Calcul du total du panier erroné quand la quantité > 1**  
   La méthode `GetTotalValue()` du panier ne multiplie pas correctement le prix unitaire par la quantité.  
   → Problème dans l’expression : `Sum(x => x.Product.Price * x.Quantity)` qui n’est pas appliquée correctement.

## Parcours d’exécution – Affichage de la page d’accueil

Voici le chemin complet parcouru par l’application depuis le lancement jusqu’à l’affichage des produits dans le navigateur :

| Namespace                                      | Classe                        | Méthode / Élément                     | Rôle / Description                                                                                   |
|------------------------------------------------|-------------------------------|---------------------------------------|------------------------------------------------------------------------------------------------------|
| `P2FixAnAppDotNetCode`                         | `Program`                     | `Main(string[] args)`                 | Point d’entrée → appelle `BuildWebHost(args).Run()`                                                  |
| `P2FixAnAppDotNetCode`                         | `Program`                     | `BuildWebHost(string[] args)`         | Construit et configure l’hôte avec la classe `Startup`                                               |
| `P2FixAnAppDotNetCode`                         | `Startup`                     | `ConfigureServices(IServiceCollection)`| Enregistre les services en DI (`IProductService`, `ICart`, `IOrderService`, repositories, etc.)   |
| `P2FixAnAppDotNetCode`                         | `Startup`                     | `Configure(IApplicationBuilder, ...)` | Configure le pipeline : fichiers statiques, localisation, session, MVC routing                      |
| Middleware                                     | Routing                       | -                                     | Résout la route `/` → appelle `ProductController.Index()`                                           |
| `P2FixAnAppDotNetCode.Controllers`            | `ProductController`           | Constructeur                          | Injection de `_productService` et `_languageService`                                                 |
| `P2FixAnAppDotNetCode.Controllers`            | `ProductController`           | `Index()`                             | Appelle `_productService.GetAllProducts()` et renvoie la vue avec la liste des produits             |
| `P2FixAnAppDotNetCode.Models.Services`        | `ProductService`              | `GetAllProducts()`                    | Récupère tous les produits via le repository                                                        |
| `P2FixAnAppDotNetCode.Components`             | `CartSummaryViewComponent`    | `Invoke()`                            | Composant affiché dans le layout pour le résumé du panier                                            |
| Vues Razor                                     | `/Views/Product/Index.cshtml` + Layout| Rendu                                 | Génération finale du HTML envoyé au navigateur                                                       |

## Lien vers l’exécutable

https://drive.google.com/file/d/11ZVZD0sqk8W_emoRAKqcrGXm_6R4EhEW/view?usp=drive_link

## Changements majeurs 

### Intégration de la langue wolof

![CoverFile](screen/langue-wolof.png)