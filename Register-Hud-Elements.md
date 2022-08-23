## Create Register Function:

```java
public class RegisterHudElement {

    /* * Register calls must be made before setupHudElements() to work at start * */
    /* * Register calls must be made after readFromConfig() if you wish to use Anaku's Status Bars Mod Menu instead of your own * */
    
    public static void registerHudElement() {
        // Reads from config file to make sure nothing is overridden.
        ConfigFileHandler.readFromConfig();
        // Sets side bar will render on.
        ModRegisterFunctions.registerShouldRenderModSettings("Mana", true);
        // Hex Color without alpha (should work with and ignore alpha but why risk it).
        ModRegisterFunctions.registerColorModSettings("Mana", 0x007FFF);
        // Alpha of element.
        ModRegisterFunctions.registerAlphaModSettings("Mana", 1.0f);
        // Rather or not icon will render by defalut
        ModRegisterFunctions.registerIconModSettings("Mana", true);
        // True = Left : False = Right
        ModRegisterFunctions.registerHudElementSide("Mana", true);
        // Actally register the bar wiht above settings
        ModRegisterFunctions.registerModHudElements(new ManaHudElement());
        // just a call to make sure bars are added to Map in time for first render.
        Settings.setupHudElements();
    }
}
```

## Call Register Function:
> Make sure it is in a place that will load after the initialization of mod.

```java
@Mixin(TitleScreen.class)
public class TitleScreenMixin {

    @Inject(at = @At("HEAD"), method = "init()V")
    private void init(CallbackInfo info) {
        /* * Best place I have found to call function to garuntee that the config is loaded before we try to access it. */
        RegisterHudElement.registerHudElement();
    }
}
```