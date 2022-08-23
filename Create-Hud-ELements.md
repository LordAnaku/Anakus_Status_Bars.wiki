> ## You will need:
> * Implement HudElements class.
> * A boolean variable to store what side of hud the bar will render.
> * An int for every progress bar included in your element.
> * (optional) Your own [Custom Textures](https://github.com/LordAnaku/Anakus_Status_Bars/wiki/Custom-Textures).

## Render Bar:

```java
    @Override
    public void renderBar() {
        getManaProgress();
        RenderHudFunctions.drawDefaultBar(getSide(), ASBModUtils.getPosYMod(getSide()), TextureRecords.DEFAULT_BAR);
        RenderHudFunctions.drawProgressBar(getSide(), ASBModUtils.getPosYMod(getSide()), TextureRecords.PROGRESS_BAR, progress, Settings.colorSettings.get("Mana"), Settings.alphaSettings.get("Mana"));
    }
```

## Render Icon:

```java
    @Override
    public void renderIcon() {
        RenderHudFunctions.drawIcon(getSide(), ASBModUtils.getPosYMod(getSide()), RegisterHudElement.MANA_ICON, 81);
    }
```

## Get/Set Render Side:

```java
    // True = right : False = left

    @Override
    public boolean getSide() {
        return renderSide;
    }

    @Override
    public HudElements setSide(boolean side) {
        this.renderSide = side;
        return this;
    }
```

## Should Render Booleans:

```java
    @Override
    public boolean shouldRender() {
        return Settings.shouldRenderSettings.get("Mana");
    }

    @Override
    public boolean shouldRenderIcon() {
        // shouldRender() Should allways be called unless you want icon to render without bar.
        return shouldRender() && Settings.iconSettings.get("Mana");
    }
```

## Hud Element ID:

```java
    @Override
    public String name() {
        // This name must match perfectly to Settings.possitionSettings or bar will not render
        return "Mana";
    }
```

## Any Code needed to set progress:

```java
    // This is an example to check if rendering is working correctly, set this to whatever math you need to get progress value float between 0 and 1.

    private void getManaProgress() {
        float mana = 50; 
        float manaMax = 100; 
        float ratio = Math.min(1, Math.max(0, mana / manaMax));
        int maxProgress = TextureUtils.PROGRESS_BAR.getWidth(); // Included texture is 81.
        progress = Math.min(maxProgress, MathHelper.ceil(ratio * maxProgress) + 2);
    }
```
