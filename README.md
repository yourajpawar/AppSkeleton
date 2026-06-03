# AppSkeleton
App Template Structure — organized for the MVVM + Coordinator pattern.

This is a folder-structure skeleton only (no source code or Xcode project). Drag the
folders into your own iOS project and populate them as you build:

- `Application/` — app lifecycle entry point (AppDelegate/SceneDelegate)
- `Coordinators/` — navigation/flow logic (`Protocols/`, `App/`)
- `Scenes/` — feature modules; each scene groups its `View/`, `ViewModel/`, `Model/` (see `_Template/`)
- `ViewModels/` — shared/global ViewModels
- `Views/` — shared UI: `Controllers/`, `StyleClasses/`, `Reusables/`, `ReusableNibs/`
- `Models/` — domain models (`Entities/`, `DTOs/`)
- `Network/` — networking (`Services/`, `Endpoints/`, `Requests/`)
- `Services/` — non-network services (persistence, analytics, etc.)
- `Core/`, `Protocols/`, `Helpers/`, `Extensions/`, `Enums/` — shared building blocks
- `Resources/` — assets (`Fonts/`, `Images/`, `JSON/`)
