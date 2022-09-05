## Create HudElementType
> ### HudElementType Arguments:
> * Element ID.
> * Render Boolean.
> * Render Side Boolean. (true = left)
> * Render Icon Boolean.
> * Render Text Boolean. (false by default for vanilla elements)
> * Color hex value.
> * Alpha float value.

```java
    public static final HudElementType MANA = new HudElementType("mana", true, true, true, false, 0x007FFF, 1);
```

---

## Create Register Function:

```java
public class RegisterHudElement {

    /* * Register calls must be made before setupHudElements() to work at start * */
    /* * Register calls must be made after readFromConfig() if you wish to use Anaku's Status Bars Mod Menu instead of your own * */
    
    public static void registerHudElement() {
        ModRegisterFunctions.registerShouldRenderModSettings(MANA.name(), MANA.shouldRender());
        ModRegisterFunctions.registerIconModSettings(MANA.name(), MANA.shouldRenderIcon());
        ModRegisterFunctions.registerTextModSettings(MANA.name(), MANA.shouldRenderText());
        ModRegisterFunctions.registerColorModSettings(MANA.name(), MANA.color());
        ModRegisterFunctions.registerTextColorModSettings(MANA.name(), MANA.color());
        ModRegisterFunctions.registerAlphaModSettings(MANA.name(), MANA.alpha());
        ModRegisterFunctions.registerHudElementSide(MANA.name(), MANA.side());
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