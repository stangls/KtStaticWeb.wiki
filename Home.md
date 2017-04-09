Welcome to the KtStaticWeb wiki!

CSS
===

Based on Azagroup CSS syntax
---

Defining CSS is easy and typesafe.
For an adequate Kotlin syntax, CSS-elements are defined using azagroup.kotlin.css.

    import azagroup.kotlin.css.*
    import net.q1cc.stefan.webFramework.staticContent.CSS
    
    object MainCss : CSS() {
    
        override fun style(): Stylesheet.() -> Unit = {
    
            body {
                backgroundColor = BLACK
                fontFamily = SANS_SERIF
                color = WHITE
            }
            
        }
        
    }

Classes
---

CSS classes can be defined in azagroup's style and may be accessed statically in a type-safe way which allows for easy UI-completion, renaming or refactoring.

    object MainCss : CSS() {
        val red = CssClass(){
            color = RED
        }
    }

Any view may now access our CSS-classes directly:

    object MyView : IHtmlView<Unit, SessionData> {
  
        override fun getCss() = setOf(MainCss)  // includes the CSS file only on this page.

        override fun render(model: Unit, session: SessionData): BODY.() -> Unit = {
            addStyleSheet(MainCss)
            span(MainCss.red) {
                +"some red text"
            }
        }

    }

Global inclusion
---
CSS-files are defined statically and compiled on-demand for browser access via URLs `/css/xyz.css`
You may include a CSS inside your view (see above). Typically we want to tell KtStaticWeb to include some main CSS file(s) in every accessed page in our main initialization routine:

    minimalWebFramework {
        addStyleSheet(MainCss)
        present("/", RootModel, RootView)
        // ...
    }

Naming
---

The name of the CSS file defaults to the class name. Another name can be defined by overwriting the `getName` method:
    object MainCss : CSS() {
        override fun getName(): String = "main"
    }

Unnamed CSS classes are given a unique identifier by default to be able to reference them from generated HTML. The name may be defined arbitrarily:
    object MainCss : CSS() {
        val red = CssClass("red"){
            color = RED
        }
    }