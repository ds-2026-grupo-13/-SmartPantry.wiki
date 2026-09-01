Acciones del sistema:

Búsqueda y detalle de productos
Guardar productos en catálogo
Agregar a despensa
Consultar alerta de vencimiento
Configurar perfil del usuario

```mermaid
classDiagram
    direction TB

    class Pantry {
        <<AggregateRoot>>
        +Guid Id
        +Guid UserId
    }
    class PantryItem {
        <<Entity>>
        +Guid Id
        +Guid ProductId
        +DateTime ExpirationDate
        +bool IsConsumed
        +string PrivateNote
    }
    class Quantity {
        <<ValueObject>>
        +decimal Value
        +string Unit
    }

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

    Pantry "1" *-- "0..*" PantryItem : contiene
    PantryItem "1" *-- "1" Quantity : mide
    Product "1" *-- "0..*" ProductIngredient : posee
    UserProfile "1" *-- "0..*" FoodPreference : configura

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
