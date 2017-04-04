![WoWoPositionAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoPositionAnimation.gif)

[WoWoPosition3DAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/WoWoPosition3DAnimation.java) changes x, y and z values of a view by method `setX`, `setY` and `setZ`. But please notice that `setZ` is available from Lollipop. So WoWoPosition3DAnimation is unable to change z value of a view below Lollipop. WoWoPosition3DAnimation is similar to [WoWoPositionAnimation](https://github.com/Nightonke/WoWoViewPager/wiki/Position-Animation), so there is no example in the demo.
```
viewAnimation.add(WoWoPosition3DAnimation.builder().page(0)
        .fromX(view.getX()).toX(0)
        .fromY(view.getY()).toY(0)
        .fromZ(view.getZ()).toZ(0)
        .ease(ease).build());
```
As mentioned in [WoWoPositionAnimation](https://github.com/Nightonke/WoWoViewPager/wiki/Position-Animation), we should add WoWoPosition3DAnimation in `onWindowFocusChanged` method. Otherwise the value of `view.getX()` maybe zero.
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
WoWoPosition3DAnimation extends [XYZPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/XYZPageAnimation.java) and [PageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/PageAnimation.java). Check more implementation details in its father classes.

#### Methods List of WoWoPosition3DAnimation.builder()
<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoPosition3DAnimationBuilderMethods.png" width=400>