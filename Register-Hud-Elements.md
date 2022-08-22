## Create Register Function:

```java
public class RegisterHudElement {

    /* * Register calls must be made before setupHudElements() to work at start * */
    /* * Register calls must be made after readFromConfig() if you wish to use Anaku's Status Bars Mod Menu instead of your own * */
    
    public static void registerHudElement() {
        ConfigFileHandler.readFromConfig();
        ModRegisterFunctions.registerShouldRenderModSettings("Mana", true);
        // Hex Color without alpha (should work with and ignore alpha but why risk it)
        ModRegisterFunctions.registerColorModSettings("Mana", 0x007FFF);
        ModRegisterFunctions.registerAlphaModSettings("Mana", 1.0f);
        ModRegisterFunctions.registerIconModSettings("Mana", true);
        // True = Left : False = Right
        ModRegisterFunctions.registerHudElementSide("Mana", true);
        ModRegisterFunctions.registerModHudElements(new ManaHudElement());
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