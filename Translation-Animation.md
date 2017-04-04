![WoWoTranslationAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoPositionAnimation.gif)

[WoWoTranslationAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/WoWoTranslationAnimation.java) changes the translation x, y values of a view with methods `setTranslationX` and `setTranslationY`. Different with [WoWoPositionAnimation](https://github.com/Nightonke/WoWoViewPager/wiki/Position-Animation), the x, y values here is relative to the original ones.
```
viewAnimation.add(WoWoTranslationAnimation.builder().page(0)
        .fromX(view.getTranslationX()).toX(-screenW / 2 + radius)
        .fromY(view.getTranslationY()).toY(-screenH / 2 + radius)
        .ease(ease).build());
```
Similar to WoWoPositionAnimation, the animation-adding job is better to do after when the views-layout happened. So in the [WoWoTranslationAnimationActivity](https://github.com/Nightonke/WoWoViewPager/blob/master/app/src/main/java/com/nightonke/wowoviewpagerexample/WoWoTranslationAnimationActivity.java) as a demo, I put the code in `onWindowFocusChanged` methods:
```
@Override
public void onWindowFocusChanged(boolean hasFocus) {
    super.onWindowFocusChanged(hasFocus);
    addAnimations();
}

private void addAnimations() {
    // Prevent duplicate adding
    if (animationAdded) return;
    animationAdded = true;

    // Add animations
}
```
WoWoTranslationAnimation extends [XYPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/XYPageAnimation.java) and [PageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/PageAnimation.java). Check more implementation details in its father classes.
#### Methods List of WoWoTranslationAnimation.builder()
<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoPositionAnimationBuilderMethods.png" width=400>