```java
@Mixin(TitleScreen.class)
public class TitleScreenMixin {

    @Inject(at = @At("HEAD"), method = "init()V")
    private void init(CallbackInfo info) {
        /* * Best place I have found to call function to guarantee that dependencies are loaded before we try to access it. */
        RegisterHudElement.registerHudElement();
    }
}
```