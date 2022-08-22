> ## IMPORTANT:
> Make sure that Settings.~~~.get(ID) call matches the one you used in [Register Hud Elements](https://github.com/LordAnaku/Anakus_Status_Bars/wiki/Register-Hud-Elements) perfectly or you risk breaking Mod Menu or worse, the entire mod.

## Mixin Class:

```java
    @Mixin(ConfigValues.class)
    public class ConfigValuesMixin
```

## Main Catagory

```java
    @Inject(at = @At("TAIL"), method = "buildMain", remap = false)
    private static void buildMain(ConfigCategory category, ConfigEntryBuilder builder, CallbackInfo ci) {
        BooleanListEntry enableManaBar = builder.startBooleanToggle(Text.translatable("option.mana_demo.enable_mana_bar"), Settings.shouldRenderSettings.get("Mana"))
                .setDefaultValue(true)
                .setSaveConsumer(newValue -> Settings.shouldRenderSettings.replace("Mana", newValue))
                .build();
        category.addEntry(enableManaBar);
    }
```

## Color Catagory

```java
    @Inject(at = @At("TAIL"), method = "buildColors", remap = false)
    private static void buildColors(ConfigCategory category, ConfigEntryBuilder builder, CallbackInfo ci) {
        ColorEntry manaBarColor = builder.startColorField(Text.translatable("option.mana_demo.mana_bar_color"), Settings.colorSettings.get("Mana"))
                .setDefaultValue(0x007FFF)
                .setSaveConsumer(newValue -> Settings.colorSettings.replace("Mana", newValue))
                .build();
        category.addEntry(manaBarColor);
    }

```

## Icon Catagory

```java
    @Inject(at = @At("TAIL"), method = "buildIcons", remap = false)
    private static void buildIcons(ConfigCategory category, ConfigEntryBuilder builder, CallbackInfo ci) {
        BooleanListEntry enableManaIcon = builder.startBooleanToggle(Text.translatable("option.mana_demo.enable_mana_icon"), Settings.iconSettings.get("Mana"))
                .setDefaultValue(true)
                .setSaveConsumer(newValue -> Settings.iconSettings.replace("Mana", newValue))
                .build();
        category.addEntry(enableManaIcon);
    }

```

> ### For more info on config menu setup: [Cloth Config](https://shedaniel.gitbook.io/cloth-config/using-cloth-config/creating-a-config-option)