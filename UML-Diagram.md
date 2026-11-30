# UML Diagram

## Object-Oriented Analysis

Class diagram for clasiCampsite. It shows every class in the app: the Compose screens, the ViewModels, DatabaseController (our only link to Firestore), the helper objects and the data models.

- **Teal** classes are models and helpers, **pink** classes are DatabaseController and the theme, and ViewModels have a pink header.
- «role» boxes (Entrant, CampsiteOwner, Admin) are a User with flags set, not separate classes.
- The pink **Colour-blind mode (WOW factor)** area shows ColorBlindMode and the theme that switches the app's colours.
- The notes on the right explain the design patterns used: Roles, Service layer (Facade), pure model rules, MVVM, Observer, Singleton, state hoisting, dependency injection by parameter and Adapter.
- The editable draw.io file is `docs/uml/clasic-uml-v4.drawio` in the repo.

[![[UML class diagram](https://github.com/CMPUT301F26clasic/Clasic-events/blob/main/docs/uml/clasic-uml-v4.png?raw=true)](https://github.com/CMPUT301F26clasic/Clasic-events/blob/main/docs/uml/clasic-uml-v4.png?raw=true)](https://github.com/CMPUT301F26clasic/Clasic-events/blob/main/docs/uml/clasic-uml-v4.png?raw=true)

*Click the diagram to open it full size.*