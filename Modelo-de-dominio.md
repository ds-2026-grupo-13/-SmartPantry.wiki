Acciones del sistema: 
- Búsqueda y detalle de productos
- Guardar productos en catálogo
- Agregar a despensa
- Consultar alerta de vencimiento
- Configurar perfil del usuario

classDiagram
    direction TB

    %% -------------------------------------------------
    %% Límite: Pantry Aggregate
    %% -------------------------------------------------
    %% ["Pantry Aggregate"]
    namespace Pantry_Aggregate {
        class Pantry {
            <<AggregateRoot>>
            +Guid Id
            +Guid UserId
        }
        class PantryItem {
            <<Entity>>
            +Guid Id
            +Guid ProductId
            +DateTime? ExpirationDate
            +bool IsConsumed
            +string PrivateNote
        }
        class Quantity {
            <<ValueObject>>
            +decimal Value
            +string Unit
        }
    }

    %% -------------------------------------------------
    %% Límite: Product Catalog Aggregate
    %% -------------------------------------------------
    %% ["Product Catalog Aggregate"]
    namespace Product_Catalog_Aggregate {
        class Product {
            <<AggregateRoot>>
            +Guid Id
            +string Barcode
            +string Name
            +string Brand
            +string ImageUrl
            +string NutriScore
            +string NovaGroup
        }
        class ProductIngredient {
            <<Entity>>
            +Guid Id
            +string Name
            +bool IsAllergen
        }
    }

    %% -------------------------------------------------
    %% Límite: User Profile & Preferences Aggregate
    %% -------------------------------------------------
    %% ["UserProfile Aggregate"]
    namespace UserProfile_Aggregate {
        class UserProfile {
            <<AggregateRoot>>
            +Guid Id
            +Guid IdentityUserId
            +string DisplayName
            +bool ShowAlertsOnScreen
        }
        class FoodPreference {
            <<Entity>>
            +Guid Id
            +string TargetName
            +string PreferenceType
        }
    }

    Pantry "1" *-- "0..*" PantryItem : contiene
    PantryItem "1" *-- "1" Quantity : mide
    Product "1" *-- "0..*" ProductIngredient : posee
    UserProfile "1" *-- "0..*" FoodPreference : configura

    %% -------------------------------------------------
    %% Servicios y Repositorios (Sin miembros ni relaciones)
    %% -------------------------------------------------
    class PantryAppService {
        <<ApplicationService>>
    }
    class ProductAppService {
        <<ApplicationService>>
    }
    class UserProfileAppService {
        <<ApplicationService>>
    }

    class IPantryRepository {
        <<Repository>>
    }
    class IProductRepository {
        <<Repository>>
    }
    class IUserProfileRepository {
        <<Repository>>
    }