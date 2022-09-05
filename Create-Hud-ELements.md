> ## You will need:
> * Implement IHudElement interface.
> * A boolean variable to store what side of hud the bar will render.
> * An int for every progress bar included in your element.
> * (optional) Your own [Custom Textures](https://github.com/LordAnaku/Anakus_Status_Bars/wiki/Custom-Textures).

## Render Bar:

```java
    @Override
    public void renderBar() {
        RenderHudFunctions.drawDefaultBar(getSide(), ASBModUtils.getPosYMod(getSide()), TextureRecords.DEFAULT_BAR);
        RenderHudFunctions.drawProgressBar(getSide(), ASBModUtils.getPosYMod(getSide()), TextureRecords.PROGRESS_BAR, getManaProgress(), Settings.colorSettings.get(MANA.name()), Settings.alphaSettings.get(MANA.name()));
    }
```

---

## Render Icon:

```java
    @Override
    public void renderIcon() {
        RenderHudFunctions.drawIcon(getSide(), ASBModUtils.getPosYMod(getSide()), RegisterHudElement.MANA_ICON, 81);
    }
```

---

## Render Text:

```java
    @Override
    public void renderText() {
        RenderHudFunctions.drawText("Text", getSide(), shouldRenderIcon(), ASBModUtils.getPosYMod(getSide()), Settings.textColorSettings.get(MANA.name()), 81);
    }
```

---

## Get/Set Render Side:

```java
    // True = right : False = left

    @Override
    public boolean getSide() {
        return renderSide;
    }

    @Override
    public IHudElement setSide(boolean side) {
        this.renderSide = side;
        return this;
    }
```

---

## Should Render Booleans:

```java
    @Override
    public boolean shouldRender() {
        return Settings.shouldRenderSettings.get(MANA.name());
    }

    @Override
    public boolean shouldRenderIcon() {
        // shouldRender() Should allways be called unless you want icon to render without bar.
        return shouldRender() && Settings.iconSettings.get(MANA.name());
    }

    @Override
    public boolean shouldRenderText() {
        return shouldRender() && Settings.textSettings.get(MANA.name());
    }
```

---

## Register Hud Element Settings:

> If this breaks Settings Menu register settings calls must be missplaced.

```java
    @Override
    public void registerSettings(ConfigCategory mainCategory, ConfigCategory iconCategory, ConfigCategory textCategory, ConfigCategory colorCategory, ConfigCategory textColorSettings, ConfigCategory alphaCategory, ConfigEntryBuilder entryBuilder) {
        BooleanListEntry toggleManaBar = entryBuilder.startBooleanToggle(Text.translatable("option.mana_demo.mana_bar"), Settings.shouldRenderSettings.get(MANA.name()))
                .setDefaultValue(MANA.shouldRender())
                .setSaveConsumer(newValue -> Settings.shouldRenderSettings.replace(MANA.name(), newValue))
                .build();
        mainCategory.addEntry(toggleManaBar);

        BooleanListEntry toggleManaIcon = entryBuilder.startBooleanToggle(Text.translatable("option.mana_demo.mana_icon"), Settings.iconSettings.get(MANA.name()))
                .setDefaultValue(MANA.shouldRenderIcon())
                .setSaveConsumer(newValue -> Settings.iconSettings.replace(MANA.name(), newValue))
                .build();
        iconCategory.addEntry(toggleManaIcon);

        BooleanListEntry toggleManaText = entryBuilder.startBooleanToggle(Text.translatable("option.mana_demo.mana_text"), Settings.textSettings.get(MANA.name()))
                .setDefaultValue(MANA.shouldRenderText())
                .setSaveConsumer(newValue -> Settings.textSettings.replace(MANA.name(), newValue))
                .build();
        textCategory.addEntry(toggleManaText);

        ColorEntry manaColor = entryBuilder.startColorField(Text.translatable("option.mana_demo.mana_color"), Settings.colorSettings.get(MANA.name()))
                .setDefaultValue(MANA.color())
                .setSaveConsumer(newValue -> Settings.colorSettings.replace(MANA.name(), newValue))
                .build();
        colorCategory.addEntry(manaColor);

        ColorEntry manaTextColor = entryBuilder.startColorField(Text.translatable("option.mana_demo.mana_text_color"), Settings.textColorSettings.get(MANA.name()))
                .setDefaultValue(MANA.color())
                .setSaveConsumer(newValue -> Settings.textColorSettings.replace(MANA.name(), newValue))
                .build();
        textColorSettings.addEntry(manaTextColor);

        FloatListEntry manaAlpha = entryBuilder.startFloatField(Text.translatable("option.mana_demo.mana_alpha"), Settings.alphaSettings.get(MANA.name()))
                .setDefaultValue(MANA.alpha())
                .setMin(0.0f)
                .setMax(1.0f)
                .setTooltip(Text.translatable("option.anakus_status_bars.alpha_tooltip"))
                .setSaveConsumer(newValue -> Settings.alphaSettings.replace(MANA.name(), MathHelper.clamp(newValue, 0, 1)))
                .build();
        alphaCategory.addEntry(manaAlpha);
    }
```

---

## Hud Element ID:

```java
    @Override
    public String name() {
        // This name must match perfectly to Setting IDs or bar will not render
        return MANA.name();
    }
```

---

## Any Code needed to set progress:

```java
    // This is an example to check if rendering is working correctly, set this to whatever math you need to get progress value float between 0 and 1.

    private int getManaProgress() {
        float mana = 10f;
        float manaMax = 20f;
        float ratio = Math.min(1, Math.max(0, mana / manaMax));
        int maxProgress = 81;
        return Math.min(maxProgress, MathHelper.ceil(ratio * maxProgress) + 2);
    }
```
