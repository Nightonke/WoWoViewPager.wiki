![WoWoPositionAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoPositionAnimation.gif)

[WoWoPositionAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/WoWoPositionAnimation.java) change x and y value of a view by method `setX` and `setY`.
```
viewAnimation.add(WoWoPositionAnimation.builder().page(0)
        .fromX(view.getX()).toX(0)
        .fromY(view.getY()).toY(0)
        .ease(ease).build());
```
Notice that we cannot get the position of a view in `onCreate` method in an activity. So, as the code in [WoWoPositionAnimationActivity](https://github.com/Nightonke/WoWoViewPager/blob/master/app/src/main/java/com/nightonke/wowoviewpagerexample/WoWoPositionAnimationActivity.java), we do the animation-adding job in `onWindowFocusChanged` method:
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
WoWoPositionAnimation extends [XYPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/XYPageAnimation.java) and [PageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/PageAnimation.java). Check more implementation details in its father classes.
#### Methods List of WoWoPositionAnimation.builder()
<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoPositionAnimationBuilderMethods.png" width=400>